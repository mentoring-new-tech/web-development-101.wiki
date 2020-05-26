1. Following our [Back-end documentation](https://github.com/mentoring-new-tech/web-development-101/wiki/3-Back-end-documentation) and [Cloudant npm documentation](https://github.com/apache/nano#dbinsertdoc-params-callback) we are going to develop the endpoints of our suppliers module:

```js
require('dotenv').config(); // module to load the '.env' file, where your environment variables will be stored
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously
const bodyParser = require('body-parser'); // Requesting the body-parser dependency installed in our project previously
const Cloudant = require('@cloudant/cloudant'); // Requesting the @cloudant/cloudant dependency installed in our project previously
const user = process.env.CLOUDANT_USER; // variable user is equals environment variable CLOUDANT_USER, stored in the '.env' file
const pw = process.env.CLOUDANT_PW; // variable pw is equals environment variable CLOUDANT_PW, stored in the '.env' file

const port = process.env.PORT; // variable port is equals environment variable PORT, stored in the '.env' file
const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening
/**
 * Setting BodyParser in our Express server:
 */
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());

app.get('/api/v1/suppliers/', (req, res, next) => {
    return res.status(200).send('GET /api/v1/suppliers/ is working')
})

app.get('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('GET /api/v1/suppliers/:id is working')
})

app.post('/api/v1/suppliers/', (req, res, next) => {
    return res.status(200).send('POST /api/v1/suppliers/ is working')
})

app.put('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('PUT /api/v1/suppliers/:id is working')
})

app.delete('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('DELETE /api/v1/suppliers/:id is working')
})

/**
 * If the server does not find any GET url matching
 * it will fall here, as * means 'everything'
 */
app.get('*', (req, res, next) => {
    return res.status(404).send('Web page not found');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* value of the variable port 
*/

app.listen(port, () => {
    console.log(`Server listening at port ${port}.`);
})
```

2. After that, we must test which one of the endpoints to see if everything is working fine:

![Testing routes](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/TestingRoutes.png)

3. Now we are going to develop the **get all** route:

```js
require('dotenv').config(); // module to load the '.env' file, where your environment variables will be stored
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously
const bodyParser = require('body-parser'); // Requesting the body-parser dependency installed in our project previously
const Cloudant = require('@cloudant/cloudant'); // Requesting the @cloudant/cloudant dependency installed in our project previously
const user = process.env.CLOUDANT_USER; // variable user is equals environment variable CLOUDANT_USER, stored in the '.env' file
const pw = process.env.CLOUDANT_PW; // variable pw is equals environment variable CLOUDANT_PW, stored in the '.env' file

const client = Cloudant({ account: user, password: pw }); // client is receiving a connection string to the Cloudant database

const port = process.env.PORT; // variable port is equals environment variable PORT, stored in the '.env' file

const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening
/**
 * Setting BodyParser in our Express server:
 */
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());

app.get('/api/v1/suppliers/', (req, res, next) => {
    const database = client.db.use('suppliers'); // We're telling which database we want to use
    /**
     * We call the 'list' method, which is a callback function
     * For any erros, we are going to throw a 500 error and
     * display 'Internal Server Error', never show to the user
     * err.message, as it is part of the developer scope, which
     * means that a regular user will be confused with this error
     * or a hacker could understand our DB structure and try to invade
     * our app
     */
    database.list({ include_docs: true },
        function (err, body) {
            if (err) {
                console.log(err.message); // For troubleshooting purposes
                return res.status(500).json({
                    success: false,
                    message: 'Internal Server Error'
                })
            }
            return res.status(200).json({
                success: true,
                data: body.rows
            })
        });
})

app.get('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('GET /api/v1/suppliers/:id is working')
})

app.post('/api/v1/suppliers/', (req, res, next) => {
    return res.status(200).send('POST /api/v1/suppliers/ is working')
})

app.put('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('PUT /api/v1/suppliers/:id is working')
})

app.delete('/api/v1/suppliers/:id', (req, res, next) => {
    return res.status(200).send('DELETE /api/v1/suppliers/:id is working')
})

/**
 * If the server does not find any GET url matching
 * it will fall here, as * means 'everything'
 */
app.get('*', (req, res, next) => {
    return res.status(404).send('Web page not found');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* value of the variable port 
*/
app.listen(port, () => {
    console.log(`Server listening at port ${port}.`);
})
```

4. You can go to your Cloudant instance and create some `suppliers` documents. Then you can test your route:

![Get All Suppliers](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/GetAllSupliers.png)

5. To test if your code is handling errors correctly you can edit the value of your Cloudant's credentials in the environment and restart the server:

![Forcing Internal Server Error](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/ForcingInternalServerError.png)

You can notice that for the client we display generic error messages and in the console of the server we can debug the real error. This is a best practice to avoid display information of our server to the client, decreasing the chances to happen a SQL Injection or confuse the user.

6. As we are going to have a lot of `suppliers` in the database, is very useful to have a function to paginate the queries result, to improve the performance of our application:

```js
app.get('/api/v1/suppliers/', (req, res, next) => {
    let query = {
        from: undefined,
        to: undefined
    } 
    /**
     * We check if the req.query.from and req.query.to are numbers and if req.query.to is higher than
     * req.query.from, if not the system is going to use the default value
     */
    if (Number(req.query.from) != 'NaN' && Number(req.query.to) != 'NaN' && Number(req.query.to) > Number(req.query.from)) {
        query.from = Number(req.query.from);
        query.to = Number(req.query.to);
    }
    console.log(query) // just to check if our if is working
    const database = client.db.use('suppliers'); // We're telling which database we want to use
    /**
     * We call the 'list' method, which is a callback function
     * For any erros, we are going to throw a 500 error and
     * display 'Internal Server Error', never show to the user
     * err.message, as it is part of the developer scope, which
     * means that a regular user will be confused with this error
     * or a hacker could understand our DB structure and try to invade
     * our app
     */
    database.list({ include_docs: true, skip: query.from, limit: query.to }, // added skip and limit for pagination purposes
        function (err, body) {
            if (err) {
                console.log(err.message); // For troubleshooting purposes
                return res.status(500).json({
                    success: false,
                    message: 'Internal Server Error'
                })
            }
            return res.status(200).json({
                success: true,
                data: body.rows
            })
        });
})

```

![Pagination tests](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/GetAllSuppliersPagination.png)

Another tests:

```sh
GET /api/v1/suppliers?from=0&to=1 200 251.676 ms - 263
{ from: 0, to: 2 }
GET /api/v1/suppliers?from=0&to=2 200 226.694 ms - 501
{ from: 0, to: 3 }
GET /api/v1/suppliers?from=0&to=3 200 190.835 ms - 739
{ from: 1, to: 3 }
GET /api/v1/suppliers?from=1&to=3 200 166.666 ms - 501
{ from: 2, to: 3 }
GET /api/v1/suppliers?from=2&to=3 200 326.926 ms - 263
{ from: undefined, to: undefined }
```

7. Now we can go ahead and start to develop the **create route**:

```js
app.post('/api/v1/suppliers/', (req, res, next) => {
    const doc = {
        name: req.body.name,
        cnpj: req.body.cnpj,
        address: req.body.address,
        tel: req.body.tel
    }
    let database = client.db.use('suppliers'); // We're telling which database we want to use
    database.insert(doc, (err, body, header) => {
        if (err) {
            console.log(err.message); // For troubleshooting purposes
            return res.status(500).json({
                success: false,
                message: 'Internal Server Error'
            })
        }
        /**
         * Insert id and rev generated in the Cloudant to our doc 
         * object to send it to the client
         */
        doc._id = body.id;
        doc._rev = body.rev;
        return res.status(200).json({
            success: true,
            data: doc
        })
    });
})
```

Test - request:

![Creating](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/CreateSupplier.png)

Test - result:

![Creating 2](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/CreateSupplier_2.png)

8. Now that our database has been populated, we can create the **getOne route**:

```js
app.get('/api/v1/suppliers/:id', (req, res, next) => {
    let id = req.params.id; // id receives value :id that came from the client url request
    let database = client.db.use('suppliers'); // We're telling which database we want to use
    database.get(id, function (err, body) {
        if (err) {
            console.log(err.message); // For troubleshooting purposes
            return res.status(500).json({
                success: false,
                message: 'Internal Server Error'
            })
        }
        return res.status(200).json({
            success: true,
            data: body
        })
    });
})
```

Test - request and result:
![Get by Id](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/GetBySupplierId.png)

9. If you try to find a document that doesn't exist, it will throw an error of 'Internal Server Error', which is wrong, because didn't happen an error in the server, the document just doesn't exist, so to fix that we use a conditional in our error handling:

```js
app.get('/api/v1/suppliers/:id', (req, res, next) => {
    let id = req.params.id; // id receives value :id that came from the client url request
    let database = client.db.use('suppliers'); // We're telling which database we want to use
    database.get(id, function (err, body) {
        if (err) {
            console.log(err.message); // For troubleshooting purposes
            if (err.message === 'missing') {
                return res.status(404).json({
                    success: false,
                    message: 'Register not found in the database'
                })
            }
            return res.status(500).json({
                success: false,
                message: 'Internal Server Error'
            })
        }
        return res.status(200).json({
            success: true,
            data: body
        })
    });
})
```

Test - request and result:

![Get by id not found](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/GetBySupplierId_2.png)

10. Now let's create our **update route**. This route should validate if the document exists, if yes it should updated the supplier in the database, otherwise it should throw a `Not found` error.

```js
app.put('/api/v1/suppliers/:id', (req, res, next) => {
    const doc = {
        _id: req.params.id, // id receives value :id that came from the client url request
        name: req.body.name,
        cnpj: req.body.cnpj,
        address: req.body.address,
        tel: req.body.tel
    }
    /**
     * In order to update a document in the Cloudant
     * we need to find its current rev first, otherwise
     * the Cloudant will just generate a new document
     */
    let id = doc._id;
    let database = client.db.use('suppliers'); // We're telling which database we want to use
    database.get(id, function (err, body) {
        if (err) {
            console.log(err.message); // For troubleshooting purposes
            if (err.message === 'missing') {
                return res.status(404).json({
                    success: false,
                    message: 'Register not found in the database'
                })
            }
            return res.status(500).json({
                success: false,
                message: 'Internal Server Error'
            })
        }
        doc._rev = body._rev // rev of the document found on the database
        database.insert(doc, (err, body, header) => { // Now the insert function will update doc instead of creating a new record
            if (err) {
                console.log(err.message); // For troubleshooting purposes
                return res.status(500).json({
                    success: false,
                    message: 'Internal Server Error'
                })
            }
            /**
             * Insert id and rev generated in the Cloudant to our doc 
             * object to send it to the client
             */
            doc._id = body.id;
            doc._rev = body.rev;
            return res.status(200).json({
                success: true,
                data: doc
            })
        });
    });
})
```

Test - request:

![Update request](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/UpdateSupplier.png)

Test - result:

![Update request - result](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/UpdateSupplier_2.png)

11. The **update route** should thrown an error, if the `_id` passed was not found:

![Update not found](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/UpdateSupplier_3.png)

12. Finally, we can create the **delete route**, that will validade if the document exists and if yes, it will remove it, otherwise it should throw a `Not found` error:

```js
app.delete('/api/v1/suppliers/:id', (req, res, next) => {
    /**
     * Like the update, the DELETE method needs an id and a rev
     */
    let id = req.params.id; // id receives value :id that came from the client url request
    let database = client.db.use('suppliers');
    database.get(id, function (err, body) {
        if (err) {
            console.log(err.message); // For troubleshooting purposes
            if (err.message === 'missing' || err.message === 'deleted') {
                return res.status(404).json({
                    success: false,
                    message: 'Register not found in the database'
                })
            }
            return res.status(500).json({
                success: false,
                message: 'Internal Server Error'
            })
        }
        database.destroy(id, body._rev, (err, body) => {
            if (err) {
                return res.status(500).json({
                    success: false,
                    message: 'Internal Server Error'
                })
            }
            return res.status(200).json({
                success: true,
                message: 'Supplier deleted successfully.'
            })
        })
    });
})
```

Test - request and result:

![Delete supplier](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/DeleteSupplier.png)

13. If we try to run the same request again, it should throw a `Not found` error, as the document has just been deleted:

![Delete document not found](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/DeleteSupplier_2.png)

## Challenge
Based in the `suppliers` routes, develop the `products` routes, based on the products documentation that you did.