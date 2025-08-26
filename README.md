## Bistro Boss Server

Node.js/Express server for a Bistro-style application with MongoDB, JWT auth, and Stripe payments.

### Prerequisites
- Node.js 18+
- A MongoDB Atlas cluster (or MongoDB URI)
- A Stripe account and secret key

### Environment variables
Create a `.env` file in the project root with:

```
PORT=5000
DB_USER=your_mongodb_username
DB_PASS=your_mongodb_password
ACCESS_TOKEN=your_jwt_secret
STRIPE_SECRET=sk_test_your_stripe_secret
```

### Install and run
```
npm install
node index.js
```

The server starts on `http://localhost:5000`.

### Health check
- GET `/` → "bistro connected"

### Authentication
- POST `/jwt` with a JSON body representing the user (e.g., `{"email":"user@example.com"}`) to receive a JWT token valid for 1 hour.
- Include the token in subsequent requests as: `Authorization: Bearer <token>`

### Admin Access
Some endpoints require admin role. Admin is determined from the `user` collection document where `role === "admin"`.

### Collections
- `user`
- `menu`
- `reviews`
- `cart`
- `payment`

### Payments
- Stripe Payment Intents are used. Send `price` in USD, server converts to cents.

### Scripts
There are no npm scripts defined for start; use `node index.js` or add your own `start` script.

### Deployment notes
- Ensure environment variables are configured on your hosting platform.
- Open the port used by the server.
- Keep `ACCESS_TOKEN` and `STRIPE_SECRET` private.

