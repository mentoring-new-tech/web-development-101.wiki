1. In our `inventory` folder, create a file called `server.js`. This file is set as the start point of our project by the `package.json`:
```js
const express = require('express'); // Requesting the express dependency installed in our project previously

const app = express(); // Using the method express 

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* port 3004
*/
app.listen(3004, () => {
    console.log('Server listening at port 3004.');
})
```
This is the simplest express server that you could make. For didactic purposes each statement of the code is commented, but when you start to develop on your own don't relay in the comments to make another developer understand your code, your code should be self explanatory (Reasonable name for variables and functions help a lot 😉), use comments just only when it is extremely necessary, such as when you've created a complex function. 

2. In order to start we run `npm start` or `node server.js`. The both ways will work, because when we run `npm start` the node.js go to the `main` key of our package.json and run it with node, in another words `npm start == node server.js`:
```sh
Server listening at port 3004.
```

3. Now that our server is up and running, lets test the '/' route. In order to do that open your `Postman`:

![Postman](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Postman.png)

You can see that our route is working properly. We use Postman because it is a powerful tool to make all types of HTTP methods, but we could use `curl` or even our `browser` to test the back-end. 

The `curl` is already installed in systems UNIX-like and is very powerful in cases that you do not have an interface to test. You could test this route by running the following command: `curl -X GET 'http://localhost:3004/' -i`. For more information about curl, you can check [here](https://docs.couchdb.org/en/stable/intro/curl.html).

Your browser seems to be a good idea, but it works just for GET methods, if you want to test other methods you must use an Ajax request, which makes test your back-end directly in the browser a not a good ideia.

4. Now our back-end web server are not displaying the routes that it is listening, to solve this problem we implement the `morgan` middleware:
```js
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously

const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* port 3004
*/
app.listen(3004, () => {
    console.log('Server listening at port 3004.');
})
```

Restart your web server. Now when you call a route in the client - your Postman - you can see in the terminal what the web server understood, and its http status:

```sh
> node server.js

Server listening at port 3004.
GET /test 404 4.505 ms - 143
GET / 200 1.863 ms - 11
```
Here the server returned an OK result for **GET /**, but it returned a NOT FOUND result for **GET /test**, as we did not create its route in our web server.

If you call the route **GET http://localhost:3004/test** in your Postman, you are going to receive the following result:
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Error</title>
    </head>
    <body>
        <pre>Cannot GET /test</pre>
    </body>
</html>
```
The message is not clear for the end user, so we are going to develop a route to display a Not found message to a user whenever the route does not exist:

```js
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously

const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/**
 * If the server does not find any GET url matching
 * it will fall where, as * means 'everything'
 */
app.get('*', (req, res, next) => {
    return res.status(404).send('Web page not found');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* port 3004
*/
app.listen(3004, () => {
    console.log('Server listening at port 3004.');
})
``` 
Restart your web server. If you run **GET http://localhost:3004/** you still receive a `Hello World` message. If you try anything that is not '/' you are going to receive a `Web page not found` error.

5. One important thing to add is that the Express uses regular expression to match an url and process the user request. So, in another words, if you set the route **GET \*** in your code first that **GET /** the express will never process **GET /** code, as it will always first match the **GET \*** route:
```js
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously

const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening

/**
 * If the server does not find any GET url matching
 * it will fall where, as * means 'everything'
 */
app.get('*', (req, res, next) => {
    return res.status(404).send('Web page not found');
})

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* port 3004
*/
app.listen(3004, () => {
    console.log('Server listening at port 3004.');
})
```
![Postman2](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/Postman_2.png)

6. Now lets set the body-parser middleware in our web server:
```js
const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously
const bodyParser = require('body-parser'); // Requesting the body-parser dependency installed in our project previously

const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening

/**
 * Setting BodyParser in our Express server:
 */
app.use(bodyParser.urlencoded({ extended: false }))
app.use(bodyParser.json())

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/**
 * If the server does not find any GET url matching
 * it will fall where, as * means 'everything'
 */
app.get('*', (req, res, next) => {
    return res.status(404).send('Web page not found');
})

/* 
* Here is where the magic happens. We are telling
* the express server that it should listen to the
* port 3004
*/
app.listen(3004, () => {
    console.log('Server listening at port 3004.');
})
```

7. One important thing to add in our express server is the capacity to read **environment variables**. Everything that is dynamic, such as user/password or configuration of the current server should be added in your `environment variables`, **avoid hard coded variables**:

- Create a `.env` file in your project root:
```sh
PORT = 3000
```

- Paste the following code in your server.js:
```js
require('dotenv').config(); // module to load the '.env' file, where your environment variables will be stored

const express = require('express'); // Requesting the express dependency installed in our project previously
const morgan = require('morgan');  // Requesting the morgan dependency installed in our project previously
const bodyParser = require('body-parser'); // Requesting the body-parser dependency installed in our project previously

const port = process.env.PORT; // variable port is equals environment variable PORT, stored in the '.env' file
const app = express(); // Using the method express 

app.use(morgan('dev')); // It will be used to display in the terminal the routes that the express server is listening

/**
 * Setting BodyParser in our Express server:
 */
app.use(bodyParser.urlencoded({ extended: false }))
app.use(bodyParser.json())

/*
* Our first route, when our express server listens
* a GET request in the '/' route it will return
* a status 200 and a string 'Hello World' to the
* client
*/
app.get('/', (req, res, next) => {
    return res.status(200).send('Hello World');
})

/**
 * If the server does not find any GET url matching
 * it will fall where, as * means 'everything'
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

- If your server is running, restart it. Otherwise run the `npm start`:
```
> node server.js

Server listening at port 3000.
```
Now the web server is listening in the port that we specified in our `.env` file.