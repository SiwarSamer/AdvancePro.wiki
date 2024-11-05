Here’s a detailed Wiki entry for the **API Server Setup** in your project. This entry explains the setup of the main Express server, its route definitions, database synchronization, and middleware configurations.

---

## API Server Setup

### Overview
The main server (`index.js`) initializes the Express application, configures middleware, sets up API routes, and synchronizes the database using Sequelize. This file serves as the entry point for the entire application, setting up routes for various modules, connecting to the database, and starting the server.

### Key Components

- **Express**: The main web server framework for handling requests and responses.
- **Sequelize**: ORM for connecting to and syncing with the database.
- **CORS**: Middleware for handling cross-origin requests.
- **Environment Variables**: Uses `.env` file for sensitive configurations like port and database credentials.

---

### Detailed Description

#### 1. Express and Middleware Setup

The Express framework is imported and initialized to create the server instance. Two important middlewares are configured:

- **CORS**: Enables Cross-Origin Resource Sharing for all routes, allowing requests from other domains.
- **JSON Parsing**: Parses JSON bodies from incoming requests for easy access to the request data.

**Code**:
```javascript
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors()); // Enable CORS for all routes
app.use(express.json()); // Parse JSON bodies
```

#### 2. Importing Routes

The server imports and registers routes for various modules. Each module has a dedicated route that defines a set of endpoints related to specific functionalities.

- **User Routes** (`userRoutes`): Handles user management, accessible via `/api/users`.
- **Auth Routes** (`authRoutes`): Manages authentication, accessible via `/api/auth`.
- **Logistics Routes** (`logisticsRoutes`): Deals with logistics-related operations, accessible via `/api/logistics`.
- **Insurance Routes** (`insuranceRoutes`): Manages insurance options and purchases, accessible via `/api/insurance`.
- **Notifications Routes** (`notificationsRoutes`): Handles notifications, accessible via `/api/notifications`.
- **Dress Routes** (`dressRoutes`): Provides weather-based dress recommendations, accessible via `/api/dresses`.

Each route file defines its own set of HTTP endpoints. For example, `userRoutes` might handle endpoints like `GET /api/users` and `POST /api/users`.

**Code**:
```javascript
const userRoutes = require('./src/modules/roles/users/user.js');
const authRoutes = require('./src/modules/auth/auth.js');
const logisticsRoutes = require('./src/modules/routes/logistics.routes.js');
const insuranceRoutes = require('./src/modules/insurance/insurance.js');
const notificationsRoutes = require('./src/modules/notifications/notificationsRoutes.js');
const dressRoutes = require('./src/modules/routes/dressRoutes.js'); // Import dress routes

// Define API routes
app.use('/api/users', userRoutes);
app.use('/api/auth', authRoutes);
app.use('/api/logistics', logisticsRoutes);
app.use('/api/insurance', insuranceRoutes);
app.use('/api/notifications', notificationsRoutes);
app.use('/api/dresses', dressRoutes); // Add dresses route
```

#### 3. Database Synchronization

The Sequelize ORM is used to connect to the database and synchronize models with the database schema. 

- **Sequelize Connection**: The database connection configuration is located in `db/connection.js`. Ensure it’s correctly set up with your database details (e.g., name, username, password).
- **Database Syncing**: `sequelize.sync()` synchronizes the model definitions with the actual database tables. If this fails, an error is logged.

**Code**:
```javascript
const sequelize = require('./db/connection.js'); // Ensure this is correctly set up for your database

// Sync database and start server
sequelize.sync()
    .then(() => console.log('Database synced'))
    .catch(err => console.error('Database sync error:', err));
```

#### 4. Starting the Server

The server listens on a specified port, either from the `.env` file or a default of `3000`. Once the server is running, it logs a success message.

**Code**:
```javascript
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

### Environment Configuration

To configure environment variables like the database connection and server port, create a `.env` file in the project root with the following values:
```
PORT=3000
WEATHER_API_KEY=your_openweather_api_key
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
GOOGLE_MAPS_API_KEY=your_GOOGLEMAPS_api_key
```

Ensure you add any additional variables as needed by your setup.

---

### Summary

The **index.js** file sets up the core structure of the server, defining middleware, connecting routes, initializing the database, and starting the server. This structure allows for modularity and scalability as each module handles its specific logic independently.