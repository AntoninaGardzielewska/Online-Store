# Online Store - Quick Start Guide

## Prerequisites

- MySQL Server installed and running
- Node.js installed
- All npm dependencies installed (`npm install`)

## Database Setup

### Option 1: Automatic Setup (Recommended)

The application automatically creates the database and tables on first run.

### Option 2: Manual Setup

If you want to set up manually:

1. **Start MySQL**:

   ```bash
   # Windows - ensure MySQL service is running
   # Or start from MySQL installation directory
   ```

2. **Create database** (in MySQL console or workbench):

   ```sql
   CREATE DATABASE IF NOT EXISTS online_store;
   USE online_store;
   ```

3. **Run the application** - it will create the table and insert sample data:
   ```bash
   npm start
   ```

## Configuration

Edit `db.js` if needed to change database connection settings:

```javascript
const pool = mysql.createPool({
  connectionLimit: 10,
  host: "localhost", // Change if MySQL is on different server
  user: "root", // Your MySQL username
  password: "", // Your MySQL password
  database: "online_store", // Database name
});
```

## Running the Application

```bash
npm start
```

Application runs on: **http://localhost:3000**

## Resetting Sample Data

If you want to reset products to default quantities:

1. Connect to MySQL
2. Run:
   ```sql
   DELETE FROM products;
   INSERT INTO products (name, price, description, quantity) VALUES
   ('Laptop', 999.99, 'High performance laptop', 5),
   ('Mouse', 29.99, 'Wireless mouse', 15),
   ('Keyboard', 79.99, 'Mechanical keyboard', 8),
   ('Monitor', 299.99, '4K UHD Monitor', 3),
   ('USB-C Cable', 12.99, '2m USB-C cable', 20),
   ('Headphones', 149.99, 'Noise-cancelling headphones', 6),
   ('Webcam', 89.99, 'Full HD webcam', 10),
   ('Desk Lamp', 49.99, 'LED desk lamp', 12);
   ```

Or restart the application (if db.js has the reset logic).

## Next Steps

1. Start MySQL
2. Run `npm start`
3. Open http://localhost:3000
4. Test the application
5. Try the race condition scenario with 2 browser windows

Enjoy your online store!
