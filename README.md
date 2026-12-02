# Post it: Backend

REST API for **Post it**, a full-stack MEAN app. The Angular client lives in [post-it-frontend](https://github.com/sidharthpatel/post-it-frontend).

## Stack

Node.js, Express, MongoDB (Mongoose), JWT authentication (jsonwebtoken, bcrypt), and file uploads to AWS S3 (multer, multer-s3).

## Structure

routes/ defines the API endpoints, controllers/ holds the request handlers, models/ holds the Mongoose schemas, and middleware/ holds shared request middleware such as authentication. app.js configures Express and server.js starts the server.

## Running locally
```
npm install
npm start
```

The server runs under nodemon. You need a MongoDB connection and AWS credentials for S3 uploads, supplied through your environment.
