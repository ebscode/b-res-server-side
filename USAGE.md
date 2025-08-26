## Usage Guide

This guide shows common flows: authenticating, checking admin, browsing menu, managing cart, and completing a payment.

### 1) Authenticate and store JWT
```bash
JWT=$(curl -s -X POST http://localhost:5000/jwt \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com"}' | jq -r .token)
echo $JWT
```

If you do not have `jq`, remove the pipe and capture manually.

### 2) Check if current user is admin
```bash
curl -s http://localhost:5000/users/admin/user@example.com \
  -H "Authorization: Bearer $JWT"
```

### 3) Browse menu and pick items
```bash
curl -s http://localhost:5000/menu | jq '.[0]'
```

### 4) Manage cart
- Add item:
```bash
curl -s -X POST http://localhost:5000/cart \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","menuId":"64f0...","quantity":1}'
```

- List cart:
```bash
curl -s "http://localhost:5000/cart?email=user@example.com"
```

- Delete cart item:
```bash
curl -s -X DELETE http://localhost:5000/cart/64f0...
```

### 5) Create a Payment Intent
```bash
curl -s -X POST http://localhost:5000/create-payment-intent \
  -H 'Content-Type: application/json' \
  -d '{"price": 25.00}'
```
Use the returned `clientSecret` on the client to confirm payment.

### 6) Record payment and clear cart
```bash
cat > payment.json <<EOF
{
  "email": "user@example.com",
  "price": 25,
  "transactionId": "ch_test_12345",
  "cartIds": ["64f0..."]
}
EOF

curl -s -X POST http://localhost:5000/payment \
  -H 'Content-Type: application/json' \
  -d @payment.json
```

### 7) Get my payments
```bash
curl -s http://localhost:5000/payments/user@example.com \
  -H "Authorization: Bearer $JWT"
```

### 8) Admin stats (optional)
```bash
curl -s http://localhost:5000/admin-stats
```

