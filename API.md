## API Reference

Base URL: `http://localhost:5000`

Authentication: JWT via `Authorization: Bearer <token>` header. Obtain a token from `/jwt`.

### Auth
#### POST /jwt
Issue a JWT for the provided user payload.

Request:
```bash
curl -X POST http://localhost:5000/jwt \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com"}'
```

Response 200:
```json
{ "token": "<jwt>" }
```

### Users
#### GET /users (protected)
List all users.

```bash
curl http://localhost:5000/users \
  -H "Authorization: Bearer $JWT"
```

Response 200: `Array<User>`

#### GET /users/admin/:email (protected)
Check if the given email is admin. Must match the token email.

```bash
curl http://localhost:5000/users/admin/user@example.com \
  -H "Authorization: Bearer $JWT"
```

Response 200:
```json
{ "admin": true }
```

#### POST /users
Create a user if not existing.

```bash
curl -X POST http://localhost:5000/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"user@example.com"}'
```

Response 200: MongoDB insert result

#### DELETE /users/:id
Delete a user by id.

```bash
curl -X DELETE http://localhost:5000/users/64f0... 
```

Response 200: MongoDB delete result

#### PATCH /users/admin/:id
Promote a user to admin.

```bash
curl -X PATCH http://localhost:5000/users/admin/64f0... \
  -H 'Content-Type: application/json'
```

Response 200: MongoDB update result

### Menu
#### GET /menu
List menu items.

```bash
curl http://localhost:5000/menu
```

#### GET /menu/:id
Get a single menu item.

```bash
curl http://localhost:5000/menu/64f0...
```

#### POST /menu (admin)
Create a menu item.

```bash
curl -X POST http://localhost:5000/menu \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $JWT" \
  -d '{"name":"Pizza","price":12.5}'
```

#### DELETE /menu/:id (admin)
Delete a menu item.

```bash
curl -X DELETE http://localhost:5000/menu/64f0... \
  -H "Authorization: Bearer $JWT"
```

### Cart
#### POST /cart
Add an item to the cart.

```bash
curl -X POST http://localhost:5000/cart \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","menuId":"64f0...","quantity":1}'
```

#### GET /cart?email=...
Get a user's cart items by email.

```bash
curl "http://localhost:5000/cart?email=user@example.com"
```

#### DELETE /cart/:id
Remove a cart item by id.

```bash
curl -X DELETE http://localhost:5000/cart/64f0...
```

### Payments
#### POST /create-payment-intent
Create a Stripe Payment Intent for the given `price` (USD). Server converts to cents.

```bash
curl -X POST http://localhost:5000/create-payment-intent \
  -H 'Content-Type: application/json' \
  -d '{"price": 25.00}'
```

Response 200:
```json
{ "clientSecret": "pi_..._secret_..." }
```

#### POST /payment
Record a successful payment and clear purchased cart items.

Body fields (example):
```json
{
  "email": "user@example.com",
  "price": 25,
  "transactionId": "ch_123",
  "cartIds": ["64f0..."]
}
```

```bash
curl -X POST http://localhost:5000/payment \
  -H 'Content-Type: application/json' \
  -d @payment.json
```

Response 200: `{ result, deleteresult }`

#### GET /payments/:email (protected)
List payments for the given email. Must match token email.

```bash
curl http://localhost:5000/payments/user@example.com \
  -H "Authorization: Bearer $JWT"
```

### Admin Stats
#### GET /admin-stats
Summary statistics for users, menu items, orders, and revenue.

```bash
curl http://localhost:5000/admin-stats
```

Response 200:
```json
{
  "users": 100,
  "manuitems": 50,
  "orders": 200,
  "revenue": 1234.56
}
```

### Root
#### GET /
Health check.

```bash
curl http://localhost:5000/
```

