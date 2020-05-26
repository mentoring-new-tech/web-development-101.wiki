Now that we have our service created, we need to be aware of a something: as our client is running in the `4200` port, the service will try a get to the `/api/v1/suppliers/` route in the 4200 as well, which will be a problem because our Back-end is running in a different port.

It could be fixed by simply hard code our port in the `suppliers.service.ts`:

```js
  getAll(): Observable<any> {
    return this.http.get('http://localhost:3000/api/v1/suppliers/');
  }
```

Although it works, this approach it's not ideal. Instead we're going to create a `proxy.config.json` to redirect routes that contains `api` in the url:

1. In the project's root folder, go to your `client/`.
2. Create a file called `proxy.config.json`:

```js
{
    "/api/*": {
      "target": "http://localhost:3000",
      "secure": false,
      "logLevel": "debug",
      "changeOrigin": true
    }
  }
```
In this case the Back-end is running in the 3000 port. If you've configured a different port in your `.env` you must update it in the `target` key as well.

3. Finally, we just need to configure our `client/package.json` by replacing the key `start` to the following line:

```js
"start": "ng serve --proxy-config proxy.config.json -o",
```
Now to run our `client` you just need to run `npm start` or `ng serve --proxy-config proxy.config.json -o`.