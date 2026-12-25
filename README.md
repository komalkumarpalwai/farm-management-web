# Farm Management Web

## Project Overview

A server-rendered site for farm products and information.

## Problem Statement

Customers need a simple way to browse farm offerings.

## Real-World Use Cases

Farm customers and visitors can use the project in the workflow below.

## Key Features

- Home and about pages.
- Product catalog.
- Individual product pages.
- Blog.
- Join page.

## User Workflow

Browse Products, open an item such as rice or milk, then visit the blog.

## Technology Stack

Node.js, Express, EJS and MongoDB.

## Architecture

Express serves EJS views and Mongoose provides MongoDB integration.

## Installation

Install Node.js and npm and provide a MongoDB connection for connected features. From the root run.

```sh
npm install
node app.js
```

## Configuration

No environment variables are documented for the standalone interface or examples. Configure external services separately if you connect them.

## Usage

Browse Products, open an item such as rice or milk, then visit the blog.

## Project Structure

- `app.js`
- `views/`
- `public/`

## API Endpoints

Server-rendered routes include

- `GET /`
- `GET /join`
- `GET /about`
- `GET /product`
- `GET /rice`
- `GET /milk`
- `GET /manjo`
- `GET /coconut`
- `GET /blog`

## Real-Time Features

Pages are returned on request; live inventory updates are not established.

## Testing

No automated test command is documented in the repository.

## Limitations

A MongoDB connection is needed for connected features.

## License

No root license file was found.

## Author

Komal Kumar Palwai  
[LinkedIn](https://www.linkedin.com/in/palwai-komalkumar-reddy/) · [Email](mailto:komalreddypalwai@gmail.com)

