# Short URL

A URL shortener built with Node.js, Express, MongoDB, and EJS. Users can sign up, log in, create short links, redirect to original URLs, and view click history.

## Features

- User signup and login
- Cookie-based JWT authentication
- Generate short IDs with `shortid`
- Redirect short URLs to their original destinations
- Track visit timestamps and total clicks
- Server-rendered EJS pages

## Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- EJS
- JSON Web Tokens
- Cookie Parser
- Nodemon

## Prerequisites

- Node.js 18 or newer
- MongoDB running locally or a MongoDB connection string

## Installation

```bash
npm install
```

## Configuration

Set the MongoDB connection string through the `MONGODB` environment variable:

```bash
export MONGODB="mongodb://localhost:27017/short-url"
```

If `MONGODB` is not set, the application uses `mongodb://localhost:27017/short-url` by default.

## Run the Application

```bash
npm start
```

The server runs at:

```text
http://localhost:8001
```

Open `/signup` to create an account, then `/login` to authenticate.

## Pages and Routes

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/signup` | User signup page |
| `POST` | `/user` | Create a user |
| `GET` | `/login` | Login page |
| `POST` | `/user/login` | Authenticate a user |
| `GET` | `/` | Dashboard with the user's short URLs |
| `POST` | `/url` | Create a short URL; requires `url` in the form body |
| `GET` | `/url/:shortId` | Redirect to the original URL and record a visit |
| `GET` | `/url/analytics/:shortId` | Return click count and visit history as JSON |

## Example

Submit this form field to create a short URL:

```text
url=https://example.com
```

The application responds with a link in this format:

```text
http://localhost:8001/url/<shortId>
```

## Project Structure

```text
Short_Url/
├── controllers/       # URL and user request handlers
├── middlewares/       # Authentication middleware
├── models/            # Mongoose URL and user models
├── routes/            # Express route definitions
├── service/           # JWT signing and verification
├── views/             # EJS templates
├── connect.js         # MongoDB connection
├── index.js           # Application entry point
└── package.json
```

## Notes

- Authentication currently uses a hard-coded JWT signing secret. It should be replaced with an environment variable for deployment.
- Passwords are currently stored and compared as plain text. Password hashing should be added before production use.

## License

ISC
