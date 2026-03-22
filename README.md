# Online Store Application

A simple Node.js-based online store with shopping cart functionality, MySQL database integration, and session-based user management.

## Features

- ✅ **Product Display**: Browse available products with details (name, price, description, quantity)
- ✅ **Shopping Cart**: Add/remove products, manage quantities through sessions
- ✅ **Checkout System**: Review cart items before purchase
- ✅ **Secure Purchase**: Database consistency checking before finalizing purchases
- ✅ **SQL Injection Prevention**: Uses parameterized queries with data binding
- ✅ **Session Management**: Each user gets their own session and shopping cart
- ✅ **POST → REDIRECT → GET Pattern**: Proper HTTP protocol usage
- ✅ **Multi-user Support**: Handles concurrent purchases and race conditions

## Technology Stack

- **Backend**: Node.js with Express.js
- **Database**: MySQL
- **Session Management**: express-session
- **Templating**: EJS
- **Body Parsing**: body-parser

## Prerequisites

- Node.js (v14 or higher)
- MySQL Server (running on localhost)
- npm (Node Package Manager)

## Installation

1. **Clone or navigate to the project directory**:

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Setup MySQL Database**:
   - Start MySQL server:
     ```bash
     # On Windows
     mysql.server start
     
     # Or ensure MySQL service is running
     ```
   - Create the database (the app will do this automatically on first run):
     ```bash
     mysql -u root
     ```
     Then in MySQL:
     ```sql
     CREATE DATABASE IF NOT EXISTS online_store;
     ```

4. **Configure Database Connection** (optional):
   - Edit `db.js` if you need to change:
     - `host`: Database server address (default: 'localhost')
     - `user`: MySQL username (default: 'root')
     - `password`: MySQL password (default: empty)
     - `database`: Database name (default: 'online_store')

## Running the Application

```bash
npm start
```

The application will start on `http://localhost:3000`

### On first run:
- The application automatically creates the `products` table
- Sample products are inserted into the database
- You can use `reset` functionality to restore sample data

## Usage

### Main Page
- View all available products
- See shopping cart count in the header
- Click "Add to Cart" to add products to your cart
- Click "Checkout" to proceed to the shopping cart

### Shopping Cart Page
- View all items in your cart
- See the quantity of each item
- Remove individual items from cart
- Options:
  - **Continue Shopping**: Return to main page without changes
  - **Cancel Purchase**: Clear entire cart and return to main page
  - **Finalize Purchase**: Process the purchase (removes products from database)


## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Main page - display all products |
| POST | `/add-to-cart` | Add product to shopping cart |
| GET | `/checkout` | View shopping cart |
| POST | `/remove-from-cart` | Remove item from cart |
| POST | `/cancel-purchase` | Clear cart and return to main page |
| POST | `/finalize-purchase` | Process purchase and remove products |

## File Structure

```
node_js/
├── main.js                 # Main application file
├── db.js                   # Database connection and queries
├── package.json            # Project dependencies
├── views/
│   ├── index.ejs          # Main product listing page
│   ├── checkout.ejs       # Shopping cart page
│   └── error.ejs          # Error page
└── README.md              # This file
```

