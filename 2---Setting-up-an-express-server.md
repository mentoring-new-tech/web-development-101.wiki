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
![](https://github.com/mentoring-new-tech/web-development-101/blob/resources/Postman.png)
