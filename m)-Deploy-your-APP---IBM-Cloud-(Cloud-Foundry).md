Right now, our **Client is running in the 4200 port** and redirecting the API calls to our **Server in the 3000 port**. It works fine in development, but it is not the right approach to deploy our application in the Cloud.

We must `build` our client app to generate `static files`, that are going to be `used in our Node web server`. Then we can use the Cloud Foundry cli to deploy it in the IBM Cloud. 

1. `cd client`