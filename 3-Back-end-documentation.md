Before start coding, **we must understand what problem we're trying to solve** and come up with the functional and non functional requirements of our solution, **in order to deliver the solution that best fits our client problems in the simplest way possible**.

Our solution is going to be a simple Inventory web app, that we are going to use to Create, Read, Update and Delete - CRUD - our suppliers and products. **The main goal is the web development itself**, so we're not going to focus in establish a relationship between suppliers and products or validate if a supplier or product is registered in our database already. **The project is not production ready**.


## Model

### Supplier
```js
{
    name: 'string',
    cnpj: 'string',
    address: 'string',
    tel: 'string'
}
```

### Product
```js
{
    name: 'string',
    total: 'number',
    price: 'number'
}
```

## Suppliers Back-end

**All routes fall under /api/v[version_number]**

### GET /suppliers/
Get all suppliers registered in the database.

**Data query:**
- **from**: In which register to start. Type Expected: number higher than or equals 0.
- **to**: In which register to finish. Type Expected: number higher than `from` parameter.

If the conditions above are not met, the system will not use the `Data query`.

**Success Response:**

**Code:** 200 OK

**Response Body:**
```js
{
    success: true,
    data: Supplier[]
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Response Body:**
```js
{
    success: false,
    message: 'string'
}
```

**Example**
```sh
curl -X GET 'http://localhost:3004/api/v1/suppliers/' -i
curl -X GET 'http://localhost:3004/api/v1/suppliers?from=0&to=10' -i
```

### GET /suppliers/:id
Get a unique supplier registered in the database, based in its `id`. 

**Success Response:**

**Code:** 200 OK

**Response Body:**
```js
{
    success: true,
    data: Supplier
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Response Body:**
```js
{
    success: false,
    message: 'string'
}
```

**Example**
```sh
curl -X GET 'http://localhost:3004/api/v1/suppliers/abc123456789' -i
```

### POST /suppliers/
Register a new supplier in the database:

**Request body:**
```js
name: 'string', 
cnpj: 'string', 
address: 'string',
tel: 'string'
```

**Success Response:**

**Code:** 200 OK

**Response Body:**
```js
{
    success: true,
    data: Supplier
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Response Body:**
```js
{
    success: false,
    message: 'string'
}
```

**Example**
```sh
curl -X POST 'http://localhost:3004/api/v1/suppliers/' -i -d '{"name": "Test", "cnpj": "123.456/0001-10", "address": "Avenida Test 123", "tel": "19 9999 9999"}'
```

### PUT /suppliers/:id
Update a supplier based in its `id`:

**Request body:**
```js
name: 'string', 
cnpj: 'string', 
address: 'string',
tel: 'string'
```

**Success Response:**

**Code:** 200 OK

**Response Body:**
```js
{
    success: true,
    data: Supplier
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Response Body:**
```js
{
    success: false,
    message: 'string'
}
```

**Example**
```sh
curl -X PUT 'http://localhost:3004/api/v1/suppliers/abc123456789' -i -d '{"name": "Test", "cnpj": "123.456/0001-10", "address": "Avenida Test 2020", "tel": "19 9999 9999"}'
```

### DELETE /suppliers/:id
Delete a supplier based in its `id`:

**Success Response:**

**Code:** 200 OK

**Response Body:**
```js
{
    success: true,
    message: 'Supplier deleted successfully.'
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Response Body:**
```js
{
    success: false,
    message: 'string'
}
```

**Example**
```sh
curl -X DELETE 'http://localhost:3004/api/v1/suppliers/abc123456789' -i 
```

## Challenge
Based in the `suppliers` back-end documentation, create the documentation of the `products` route.
