# Food ordering · API and live location updates

Express handles accounts, shops, menu items and orders. Socket.IO shares the HTTP server and handles connections and location updates. MongoDB stores application data.

[React frontend](https://github.com/iamzaidakbar/food-ordering-app-frontend) · [Server entry point](index.js) · [Socket events](socket.js)

## Follow the order lifecycle

The [order router](routes/order.routes.js) connects authenticated requests to the [order controllers](controllers/order.controllers.js).

| Request | Purpose |
| --- | --- |
| `POST /api/order/place-order` | Submit an order |
| `POST /api/order/verify-payment` | Verify payment |
| `GET /api/order/my-orders` | Retrieve the signed-in user’s orders |

For delivery tracking, see how [socket.js](socket.js) handles the `identity` and `updateLocation` events. The other REST routes are grouped under `/api/auth`, `/api/user`, `/api/shop` and `/api/item`.

## Local development

Install dependencies with `npm install`. Start MongoDB and set these connection values in a local, untracked `.env` file.

```dotenv
PORT=8000
MONGODB_URL=mongodb://127.0.0.1:27017/food_ordering
```

Run `npm run dev`. These settings cover the HTTP port and database connection only. Configure the relevant service credentials before exercising authentication, payments or delivery verification.

The server defaults to port 5000, while the React app targets **8000**. Both Express and Socket.IO expect the frontend at **http://localhost:5173**.
