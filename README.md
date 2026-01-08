# QWER - Ecommerce Spring Boot Application

A full-featured ecommerce REST API built with Spring Boot and H2 in-memory database. This application provides complete functionality for managing users, categories, products, and orders.

## Prerequisites

- Java 17 or higher
- Maven 3.6+

**Note:** No database installation required! H2 is an embedded in-memory database that runs automatically with the application.

## Setup Instructions

### 1. Build the Project

```bash
mvn clean install
```

### 2. Run the Application

```bash
mvn spring-boot:run
```

Or run the main class `QwerApplication` from your IDE.

The application will start on `http://localhost:8080`

### 3. Access H2 Console (Optional)

The H2 database console is available at `http://localhost:8080/h2-console`

**Connection Details:**
- JDBC URL: `jdbc:h2:mem:qwerdb`
- Username: `sa`
- Password: (leave empty)

**Note:** The database is in-memory, so all data will be lost when the application stops.

## API Endpoints

### Users API (`/api/users`)

- **GET** `/api/users` - Get all users
- **GET** `/api/users/{id}` - Get user by ID
- **POST** `/api/users` - Create a new user
- **PUT** `/api/users/{id}` - Update user by ID
- **DELETE** `/api/users/{id}` - Delete user by ID

### Categories API (`/api/categories`)

- **GET** `/api/categories` - Get all categories
- **GET** `/api/categories/{id}` - Get category by ID
- **POST** `/api/categories` - Create a new category
- **PUT** `/api/categories/{id}` - Update category by ID
- **DELETE** `/api/categories/{id}` - Delete category by ID

### Products API (`/api/products`)

- **GET** `/api/products` - Get all products
- **GET** `/api/products/available` - Get all available products (in stock)
- **GET** `/api/products/{id}` - Get product by ID
- **GET** `/api/products/category/{categoryId}` - Get products by category
- **GET** `/api/products/search?name={name}` - Search products by name
- **GET** `/api/products/price-range?minPrice={min}&maxPrice={max}` - Filter products by price range
- **POST** `/api/products` - Create a new product
- **PUT** `/api/products/{id}` - Update product by ID
- **DELETE** `/api/products/{id}` - Delete product by ID

### Orders API (`/api/orders`)

- **GET** `/api/orders` - Get all orders
- **GET** `/api/orders/{id}` - Get order by ID
- **GET** `/api/orders/user/{userId}` - Get all orders for a specific user
- **GET** `/api/orders/status/{status}` - Get orders by status (PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELLED)
- **POST** `/api/orders` - Create a new order
- **PUT** `/api/orders/{id}/status?status={status}` - Update order status
- **DELETE** `/api/orders/{id}` - Delete order by ID

## Example API Requests

### Users

#### Create a User
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com"
  }'
```

#### Get All Users
```bash
curl http://localhost:8080/api/users
```

#### Get User by ID
```bash
curl http://localhost:8080/api/users/1
```

### Categories

#### Create a Category
```bash
curl -X POST http://localhost:8080/api/categories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Electronics",
    "description": "Electronic devices and gadgets"
  }'
```

#### Get All Categories
```bash
curl http://localhost:8080/api/categories
```

### Products

#### Create a Product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laptop",
    "description": "High-performance laptop with 16GB RAM",
    "price": 999.99,
    "stock": 50,
    "imageUrl": "https://example.com/laptop.jpg",
    "category": {
      "id": 1
    }
  }'
```

#### Get Available Products
```bash
curl http://localhost:8080/api/products/available
```

#### Search Products
```bash
curl "http://localhost:8080/api/products/search?name=laptop"
```

#### Filter by Price Range
```bash
curl "http://localhost:8080/api/products/price-range?minPrice=100&maxPrice=500"
```

#### Get Products by Category
```bash
curl http://localhost:8080/api/products/category/1
```

### Orders

#### Create an Order
```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "shippingAddress": "123 Main St, City, Country, 12345",
    "items": [
      {
        "productId": 1,
        "quantity": 2
      },
      {
        "productId": 2,
        "quantity": 1
      }
    ]
  }'
```

#### Get User's Orders
```bash
curl http://localhost:8080/api/orders/user/1
```

#### Update Order Status
```bash
curl -X PUT "http://localhost:8080/api/orders/1/status?status=SHIPPED"
```

#### Get Orders by Status
```bash
curl http://localhost:8080/api/orders/status/PENDING
```

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/qwer/
│   │       ├── QwerApplication.java
│   │       ├── controller/
│   │       │   ├── UserController.java
│   │       │   ├── CategoryController.java
│   │       │   ├── ProductController.java
│   │       │   └── OrderController.java
│   │       ├── model/
│   │       │   ├── User.java
│   │       │   ├── Category.java
│   │       │   ├── Product.java
│   │       │   ├── Order.java
│   │       │   └── OrderItem.java
│   │       ├── repository/
│   │       │   ├── UserRepository.java
│   │       │   ├── CategoryRepository.java
│   │       │   ├── ProductRepository.java
│   │       │   ├── OrderRepository.java
│   │       │   └── OrderItemRepository.java
│   │       └── service/
│   │           ├── UserService.java
│   │           ├── CategoryService.java
│   │           ├── ProductService.java
│   │           └── OrderService.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/
        └── com/example/qwer/
```

## Database Schema

### Entities and Relationships

- **User** (1) → (N) **Order**: One user can have many orders
- **Category** (1) → (N) **Product**: One category can have many products
- **Order** (1) → (N) **OrderItem**: One order can have many order items
- **Product** (1) → (N) **OrderItem**: One product can be in many order items

### Entity Details

#### User
- `id` (Long, Primary Key)
- `name` (String, Required, 2-100 characters)
- `email` (String, Required, Unique, Valid Email)
- `createdAt` (LocalDateTime, Auto-generated)
- `updatedAt` (LocalDateTime, Auto-updated)

#### Category
- `id` (Long, Primary Key)
- `name` (String, Required, Unique, 2-100 characters)
- `description` (String, Optional, Max 500 characters)
- `createdAt` (LocalDateTime, Auto-generated)
- `updatedAt` (LocalDateTime, Auto-updated)

#### Product
- `id` (Long, Primary Key)
- `name` (String, Required, 2-200 characters)
- `description` (String, Optional, Max 1000 characters)
- `price` (BigDecimal, Required, > 0)
- `stock` (Integer, Required)
- `imageUrl` (String, Optional, Max 500 characters)
- `category` (Category, Required, Foreign Key)
- `createdAt` (LocalDateTime, Auto-generated)
- `updatedAt` (LocalDateTime, Auto-updated)

#### Order
- `id` (Long, Primary Key)
- `user` (User, Required, Foreign Key)
- `totalAmount` (BigDecimal, Auto-calculated)
- `status` (OrderStatus: PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELLED)
- `shippingAddress` (String, Optional, Max 500 characters)
- `createdAt` (LocalDateTime, Auto-generated)
- `updatedAt` (LocalDateTime, Auto-updated)

#### OrderItem
- `id` (Long, Primary Key)
- `order` (Order, Required, Foreign Key)
- `product` (Product, Required, Foreign Key)
- `quantity` (Integer, Required, Min: 1)
- `price` (BigDecimal, Required, Snapshot of product price at time of order)
- `subtotal` (BigDecimal, Auto-calculated: price × quantity)

## Features

### Core Functionality
- ✅ User management (CRUD operations)
- ✅ Category management (CRUD operations)
- ✅ Product management (CRUD operations)
- ✅ Order management (Create, Read, Update Status, Delete)
- ✅ Product search and filtering
- ✅ Stock management and validation
- ✅ Automatic order total calculation
- ✅ Order status tracking

### Business Logic
- **Stock Validation**: Prevents orders when products are out of stock
- **Automatic Stock Deduction**: Stock is automatically reduced when orders are created
- **Price Snapshot**: Order items store the product price at the time of order
- **Subtotal Calculation**: Order item subtotals are automatically calculated
- **Order Total**: Order total is calculated from all order items

### Validation
- Email uniqueness validation for users
- Category name uniqueness validation
- Product price must be greater than 0
- Stock quantity validation
- Input validation using Jakarta Bean Validation
- Stock availability checks before order creation

## Technologies Used

- **Spring Boot 3.2.0** - Application framework
- **Spring Data JPA** - Data persistence
- **H2 Database** - In-memory database
- **Jakarta Bean Validation** - Input validation
- **Maven** - Build tool
- **Java 17** - Programming language

## Workflow Example

1. **Create a User**
   ```bash
   POST /api/users
   ```

2. **Create a Category**
   ```bash
   POST /api/categories
   ```

3. **Create Products**
   ```bash
   POST /api/products
   ```

4. **Browse/Search Products**
   ```bash
   GET /api/products/available
   GET /api/products/search?name=laptop
   ```

5. **Create an Order**
   ```bash
   POST /api/orders
   ```
   - Automatically validates stock availability
   - Deducts stock from products
   - Calculates order total

6. **Track Order Status**
   ```bash
   GET /api/orders/user/{userId}
   PUT /api/orders/{id}/status?status=SHIPPED
   ```

## Notes

- The database is **in-memory** - all data is lost when the application stops
- Tables are automatically created on application startup via Hibernate DDL
- All timestamps (`createdAt`, `updatedAt`) are automatically managed
- Order items store a snapshot of the product price at the time of order
- Stock is validated and automatically deducted when orders are created
