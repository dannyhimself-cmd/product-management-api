# Product Management API

A RESTful product management API built with **NestJS**, **TypeScript**, **TypeORM**, and **MySQL**. This project demonstrates backend fundamentals such as layered architecture, request validation, centralized error handling, database migrations, filtering, and cursor-based pagination.

## Features

- Product CRUD endpoints.
- DTO-based request validation with `class-validator` and `class-transformer`.
- Global validation that rejects unknown request properties.
- Centralized exception handling and a standardized success response envelope.
- Product search by name and filtering by minimum/maximum price.
- Cursor-based pagination with configurable sorting.
- Stable sorting with an ID tie-breaker when sorting by name or price.
- TypeORM migrations with automatic schema synchronization disabled.
- Environment-based configuration.
- Interactive API documentation with Swagger.
- Deployed API and MySQL database on Railway.

## Tech Stack

| Category | Technology |
|---|---|
| Runtime | Node.js |
| Framework | NestJS |
| Language | TypeScript |
| Database | MySQL |
| ORM | TypeORM |
| Validation | class-validator, class-transformer |
| API documentation | Swagger / OpenAPI |
| Testing tools | Vitest, Supertest |
| Deployment | Railway |

## Architecture

The application follows a straightforward controller-service-repository flow:

```text
Client
  |
  v
ProductsController
  |
  v
ProductsService
  |
  v
TypeORM Repository
  |
  v
MySQL
```

- **Controller:** maps HTTP requests to application operations.
- **Service:** contains product business logic and query construction.
- **Repository:** handles persistence through TypeORM.
- **DTOs:** define and validate incoming request data.
- **Global filter/interceptor:** standardize error handling and successful responses.

## Project Structure

```text
src/
├── common/
│   ├── filters/
│   └── interceptor/
├── config/
├── database/
│   ├── migrations/
│   └── data-source.ts
├── products/
│   ├── dto/
│   ├── entities/
│   ├── products.controller.ts
│   ├── products.service.ts
│   └── products.module.ts
├── app.module.ts
└── main.ts
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MySQL

### 1. Clone the repository

```bash
git clone https://github.com/dannyhimself-cmd/product-management-api.git
cd product-management-api
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

The application loads its environment file based on `NODE_ENV`:

- `.env.development` when `NODE_ENV=development` or is not set.
- `.env.production` when `NODE_ENV=production`.

For local development, create `.env.development` from the example file.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env.development
```

**macOS / Linux**

```bash
cp .env.example .env.development
```

Configure the values in `.env.development`:

```env
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_DATABASE=product_management
PORT=3000
```

Update the database credentials to match your local MySQL configuration. Create the database named by `DB_DATABASE` before running migrations.

> Do not commit environment files containing real credentials. The committed `.env.example` is a template and is not loaded directly by the application.

### 4. Run database migrations

The project uses TypeORM migrations and has `synchronize: false`; create or update the schema by running migrations.

**Windows PowerShell**

```powershell
$env:NODE_ENV="development"
npm run typeorm -- migration:run -d src/database/data-source.ts
```

**macOS / Linux**

```bash
NODE_ENV=development npm run typeorm -- migration:run -d src/database/data-source.ts
```

Other useful migration commands:

```bash
npm run typeorm -- migration:show -d src/database/data-source.ts
npm run typeorm -- migration:revert -d src/database/data-source.ts
```

### 5. Start the development server

```bash
npm run start:dev
```

The API is available at:

```text
http://localhost:3000
```

## API Documentation

Swagger UI is available while the application is running:

```text
http://localhost:3000/api/docs
```

## API Reference

Base path: `/products`

| Method | Endpoint | Description | Success status |
|---|---|---|---|
| `POST` | `/products` | Create a product | `201 Created` |
| `GET` | `/products` | List products | `200 OK` |
| `GET` | `/products/:id` | Get a product by ID | `200 OK` |
| `PATCH` | `/products/:id` | Update a product | `200 OK` |
| `DELETE` | `/products/:id` | Delete a product | `204 No Content` |

### Create a product

`POST /products`

Request body:

```json
{
  "name": "Mechanical Keyboard",
  "price": 129.99
}
```

The product name is validated and normalized, and the price must be a positive number.

### List products

`GET /products`

Supported query parameters:

| Parameter | Default | Description |
|---|---|---|
| `limit` | `10` | Number of products to return (1–100) |
| `cursor` | — | Cursor returned by the previous response |
| `search` | — | Search product names |
| `minPrice` | — | Minimum price (inclusive) |
| `maxPrice` | — | Maximum price (inclusive) |
| `sortBy` | `id` | Sort field: `id`, `name`, or `price` |
| `order` | `ASC` | Sort direction: `ASC` or `DESC` |

Example first-page request:

```http
GET /products?limit=10&search=keyboard&minPrice=100&sortBy=price&order=DESC
```

The list response contains:

- `data`: products returned for the current page.
- `meta.limit`: requested page size.
- `meta.total`: number of products matching the filters, before cursor pagination is applied.
- `meta.hasNextPage`: whether another page is available.
- `meta.nextCursor`: cursor for the next request, or `null` when there is no next page.

To retrieve the next page, pass the returned cursor along with the same sorting configuration:

```http
GET /products?limit=10&sortBy=price&order=DESC&cursor=<nextCursor>
```

When sorting by `name` or `price`, product ID is used as a secondary sort key to keep records with equal values in a deterministic order. The cursor stores the sort value, product ID, sort field, and sort direction. The API validates that the cursor's sorting configuration matches the request.

### Get, update, and delete a product

```http
GET /products/1
PATCH /products/1
DELETE /products/1
```

Example update body:

```json
{
  "price": 119.99
}
```

The update endpoint accepts partial product data.

## Database Schema

### `products`

| Column | Type | Description |
|---|---|---|
| `id` | `INT` | Auto-increment primary key |
| `name` | `VARCHAR(100)` | Product name |
| `price` | `DECIMAL(10,2)` | Product price |

Schema changes are managed through TypeORM migrations. Automatic schema synchronization is disabled.

## Validation and Error Handling

A global `ValidationPipe` is configured with:

- `whitelist: true` to remove properties that are not declared in the DTO.
- `forbidNonWhitelisted: true` to reject requests containing unknown properties.
- `transform: true` to transform incoming values into their expected types.

A global exception filter returns a consistent error structure. For example, requesting a product that does not exist returns a `404 Not Found` response:

```json
{
  "statusCode": 404,
  "message": "Product 1 not found!",
  "timestamp": "2026-01-01T10:00:00.000Z",
  "path": "/products/1"
}
```

Successful responses are handled by a global response interceptor.

## Production

Create `.env.production` using `.env.example` as a template, configure the production database, and run the production migration before starting the server.

**Windows PowerShell**

```powershell
$env:NODE_ENV="production"
npm run typeorm -- migration:run -d src/database/data-source.ts
npm run build
npm run start:prod
```

**macOS / Linux**

```bash
NODE_ENV=production npm run typeorm -- migration:run -d src/database/data-source.ts
NODE_ENV=production npm run build
NODE_ENV=production npm run start:prod
```

The production server runs the compiled application from `dist/`.

## Deployment

The application is deployed on **Railway**, with the NestJS API and MySQL database running as separate services.

- Database connection settings are provided through Railway environment variables.
- The production database schema is managed with TypeORM migrations.
- Automatic schema synchronization remains disabled (`synchronize: false`).
- The deployed API has been verified to start successfully, connect to MySQL, and serve the product endpoints.
- Product creation, retrieval, update, deletion, and list pagination responses were tested against the deployed API.

Set the required database environment variables in the API service using Railway's variable references to the MySQL service. Never commit production credentials or copy private database credentials into this README.

## License

This project was built for learning and portfolio purposes. No license has been specified.
