Now we're going to integrate the `add-supplier`, `edit-supplier` and `list-supplier` with the `suppliers` service.

1. First of all, we need a terminal for the server, and other for the client:

**Terminal 1 - Server**
```sh
npm start

> node server.js

Server listening at port 3000.
```

**Terminal 2 - Client**
```sh
npm start

10% building 3/3 modules 0 active[HPM] Proxy created: /api  ->  http://localhost:3000
[HPM] Subscribed to http-proxy events:  [ 'error', 'close' ]
ℹ ｢wds｣: Project is running at http://localhost:4200/webpack-dev-server/
ℹ ｢wds｣: webpack output is served from /
ℹ ｢wds｣: 404s will fallback to //index.html

chunk {main} main.js, main.js.map (main) 51.4 kB [initial] [rendered]
chunk {polyfills} polyfills.js, polyfills.js.map (polyfills) 268 kB [initial] [rendered]
chunk {runtime} runtime.js, runtime.js.map (runtime) 6.15 kB [entry] [rendered]
chunk {scripts} scripts.js, scripts.js.map (scripts) 469 kB [entry] [rendered]
chunk {styles} styles.js, styles.js.map (styles) 694 kB [initial] [rendered]
chunk {vendor} vendor.js, vendor.js.map (vendor) 4.18 MB [initial] [rendered]
Date: 2020-05-17T22:33:19.844Z - Hash: c1a5aabf2240e3163a02 - Time: 10341ms
** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **
ℹ ｢wdm｣: Compiled successfully.
```


2. Now let's integrate the `list-supplier` component. This component returns a list of all suppliers registered in the system, so it's going to use the `getAll()` method of `suppliers.service.ts`:

