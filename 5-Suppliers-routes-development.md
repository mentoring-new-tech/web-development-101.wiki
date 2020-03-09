1. Following our [Back-end documentation](https://github.com/mentoring-new-tech/web-development-101/wiki/3-Back-end-documentation) we are going to develop the endpoints of our suppliers module:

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