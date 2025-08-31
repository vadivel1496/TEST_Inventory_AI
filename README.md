# Inventory Management API

A comprehensive RESTful API for inventory management built with Node.js, Express.js, and PostgreSQL. This API provides full CRUD operations for products and categories, stock tracking, analytics, and reporting capabilities.

## 🚀 Features

- **Product Management**: Full CRUD operations with search, filtering, and pagination
- **Category Management**: Organize products into categories with validation
- **Stock Tracking**: Monitor stock levels, movements, and alerts
- **Analytics & Reporting**: Dashboard, stock value reports, and performance analytics
- **Authentication & Authorization**: JWT-based security with role-based access control
- **Data Validation**: Comprehensive input validation using Joi
- **Audit Trail**: Track all changes and user actions
- **API Documentation**: Complete Swagger/OpenAPI documentation
- **Docker Support**: Multi-container setup with PostgreSQL and Adminer
- **Testing**: Comprehensive test suite with Jest and Supertest

## 🛠️ Technology Stack

- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Joi
- **Documentation**: Swagger/OpenAPI 3.0
- **Testing**: Jest + Supertest
- **Logging**: Winston
- **Containerization**: Docker + Docker Compose
- **Database Management**: Adminer

## 📋 Prerequisites

- Node.js (v18 or higher)
- Docker and Docker Compose
- Git

## 🚀 Quick Start

### Option 1: Using Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Inventory_AI
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env file with your configuration
   ```

3. **Start the application**
   ```bash
   docker-compose up -d
   ```

4. **Access the services**
   - API: http://localhost:3000
   - API Documentation: http://localhost:3000/api-docs
   - Database Admin (Adminer): http://localhost:8080

### Option 2: Local Development

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Set up PostgreSQL database**
   - Install PostgreSQL
   - Create a database named `inventory_db`
   - Create a user with appropriate permissions

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Update DATABASE_URL and other variables
   ```

4. **Run database migrations**
   ```bash
   npm run migrate
   ```

5. **Seed the database (optional)**
   ```bash
   npm run seed
   ```

6. **Start the application**
   ```bash
   npm run dev
   ```

## 📚 API Documentation

### Authentication

All API endpoints (except login/register) require authentication using JWT tokens.

#### Login
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "admin@inventory.com",
  "password": "admin123"
}
```

#### Register
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "role": "user"
}
```

### Products API

#### Get All Products
```http
GET /api/v1/products?page=1&limit=10&search=laptop&category_id=1&min_price=100&max_price=1000
Authorization: Bearer <token>
```

#### Create Product
```http
POST /api/v1/products
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Laptop Computer",
  "description": "High-performance laptop",
  "sku": "LAPTOP-001",
  "category_id": 1,
  "price": 999.99,
  "quantity": 25,
  "supplier_info": "TechCorp Inc."
}
```

#### Update Product
```http
PUT /api/v1/products/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Updated Laptop",
  "price": 899.99,
  "quantity": 30
}
```

#### Delete Product (Soft Delete)
```http
DELETE /api/v1/products/:id
Authorization: Bearer <token>
```

### Categories API

#### Get All Categories
```http
GET /api/v1/categories
Authorization: Bearer <token>
```

#### Create Category
```http
POST /api/v1/categories
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Electronics",
  "description": "Electronic devices and accessories"
}
```

### Stock Management API

#### Update Stock
```http
POST /api/v1/stock/update
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": 1,
  "quantity": 10,
  "movement_type": "in",
  "notes": "Stock received from supplier"
}
```

#### Get Low Stock Products
```http
GET /api/v1/stock/low-stock
Authorization: Bearer <token>
```

#### Get Stock Movements
```http
GET /api/v1/stock/movements?product_id=1&movement_type=in&start_date=2024-01-01&end_date=2024-12-31
Authorization: Bearer <token>
```

### Analytics API

#### Dashboard Summary
```http
GET /api/v1/analytics/dashboard
Authorization: Bearer <token>
```

#### Advanced Search
```http
GET /api/v1/analytics/search?query=laptop&category_id=1&min_price=500&stock_level=in_stock
Authorization: Bearer <token>
```

#### Stock Value Report
```http
GET /api/v1/analytics/stock-value
Authorization: Bearer <token>
```

## 🗄️ Database Schema

### Tables

1. **users** - User accounts and authentication
2. **categories** - Product categories
3. **products** - Inventory items
4. **stock_movements** - Stock transaction history
5. **audit_logs** - System audit trail

### Key Relationships

- Products belong to Categories (foreign key)
- Stock movements reference Products and Users
- Audit logs track all system changes

## 🧪 Testing

### Run Tests
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Test Structure
- `src/tests/auth.test.js` - Authentication tests
- `src/tests/products.test.js` - Product management tests
- `src/tests/categories.test.js` - Category management tests
- `src/tests/stock.test.js` - Stock management tests
- `src/tests/analytics.test.js` - Analytics and reporting tests

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://inventory_user:inventory_pass@localhost:5432/inventory_db` |
| `JWT_SECRET` | JWT signing secret | `your-super-secret-jwt-key-change-in-production` |
| `JWT_EXPIRES_IN` | JWT token expiration | `24h` |
| `PORT` | Server port | `3000` |
| `NODE_ENV` | Environment mode | `development` |
| `CORS_ORIGIN` | CORS allowed origin | `http://localhost:4200` |
| `LOG_LEVEL` | Logging level | `info` |

### Docker Configuration

The application uses Docker Compose with three services:
- **app**: Node.js application
- **postgres**: PostgreSQL database
- **adminer**: Database management interface

## 📊 API Response Format

All API responses follow a consistent format:

### Success Response
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcrypt for password security
- **Role-Based Access Control**: Admin and user roles
- **Input Validation**: Comprehensive validation using Joi
- **Rate Limiting**: API rate limiting to prevent abuse
- **CORS Protection**: Configurable CORS settings
- **Helmet**: Security headers middleware

## 📈 Monitoring and Logging

- **Winston Logging**: Structured logging with multiple transports
- **Request Logging**: All API requests are logged
- **Error Tracking**: Comprehensive error handling and logging
- **Health Checks**: Application health monitoring

## 🚀 Deployment

### Production Deployment

1. **Update environment variables**
   ```bash
   # Set production values
   NODE_ENV=production
   JWT_SECRET=<strong-secret-key>
   DATABASE_URL=<production-database-url>
   ```

2. **Build and deploy**
   ```bash
   # Using Docker
   docker-compose -f docker-compose.prod.yml up -d
   
   # Or using PM2
   npm install -g pm2
   pm2 start src/app.js --name inventory-api
   ```

### Environment-Specific Configurations

- **Development**: Hot reloading, detailed logging
- **Production**: Optimized performance, minimal logging
- **Testing**: Isolated test database, mock services

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Check the API documentation at `/api-docs`
- Review the test files for usage examples
- Open an issue on GitHub

## 🔄 Changelog

### v1.0.0
- Initial release
- Complete CRUD operations for products and categories
- Stock management with movements and alerts
- Analytics and reporting features
- JWT authentication and authorization
- Comprehensive test suite
- Docker support with multi-container setup
- Swagger API documentation
