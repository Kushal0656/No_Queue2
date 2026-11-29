# No Queue

A digital queue system. Customers scan a QR code to join a queue, get a token, and watch their position update live instead of standing in line.

## Features

- Join a queue by scanning a QR code
- Live token and queue position tracking
- User authentication and push notifications
- Google Maps integration
- Admin dashboard for slot booking, token generation and live queue monitoring
- 25+ REST APIs

## Structure

```
client/   → frontend
server/   → Node.js + Express API
```

## Tech stack

Node.js, Express.js, Firebase Firestore, Google Maps API

## Running locally

```bash
npm install
# add your Firebase config and Google Maps API key
npm start
```
