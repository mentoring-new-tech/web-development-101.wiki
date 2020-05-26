1. Create a folder called `inventory`

2. `cd inventory` 

3. In order to initiate a node.js project, run `npm init`. You're going to change just the `description`, `main`, `author` and `license` keys, the other ones will use the default value:
```js
{
  "name": "inventory",
  "version": "1.0.0",
  "description": "Basic project to understand how to create an web app with Node.js, Angular and Cloudant NoSQL database",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "your@email",
  "license": "Apache-2.0"
}
```
This is your **package.json**. This file is very important because it carries all the dependencies that your project needs and what file starts your project - in this case the file `server.js`. When we deploy this project later on in the Cloud this file will be essential to a good deploy.

4. Now we need to install our project dependencies: `npm install --save @cloudant/cloudant dotenv express morgan body-parser`. The `npm install` when used with the `--save` flag automatically saves the dependencies - or NPM (Node Package Manager)- in the `package.json` file:
```js
{
  "name": "inventory",
  "version": "1.0.0",
  "description": "Basic project to understand how to create an web app with Node.js, Angular and Cloudant NoSQL database",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "your@email",
  "license": "Apache-2.0",
  "dependencies": {
    "@cloudant/cloudant": "^4.2.3",
    "body-parser": "^1.19.0",
    "dotenv": "^8.2.0",
    "express": "^4.17.1",
    "morgan": "^1.9.1"
  }
}
```
- **@cloudant/cloudant**: Used to make CRUD in the Cloudant database.
- **body-parser**: Used to parse the body of a request to an object.
- **dotenv**: Used to load environment variables to the project. Ex.: Cloudant username and password.
- **express**: Used to create a web server.
- **morgan**: Used as a middleware of the express server, in order to format the URL messages.

One thing that is very important to add is that you should always look if there is a dependency that already delivers what you need to do, before start coding... it could save you some time 😉. In order to find node packages you can access the [NPM official web site](https://www.npmjs.com/).

You may be noticed that the previous command generated a folder called `node_modules` and a `package-lock.json` file. The `node_modules` is where all your dependencies code are located, you **should not modify any code in this folder**, because when we move our code to a GitHub repository or Cloud this file doesn't come with the code. The `package-lock.json` describes the exact dependency tree of all the project packages, it is automatically generated for any operations where `npm` modifies either the `node_modules tree`, or `package.json`.