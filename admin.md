Here’s a refined explanation for your GitHub Wiki:

---

### Admin Controller (`admin.controller.js`)

The **Admin Controller** handles various administrative operations related to managing dresses in the inventory. It uses several dependencies and models to ensure secure and efficient functionality.

---

#### Dependencies
- **bcrypt**: Utilized for password hashing, though not directly used in this controller (likely part of the authentication process elsewhere).
- **jwt**: Manages JSON Web Tokens (JWTs) to secure API endpoints, ensuring only authorized access.
- **Admin and Dress models**: These represent the database tables for administrators and dresses, respectively.

---

### Controller Functions

Each function is implemented as an asynchronous Express route handler, responsible for executing specific administrative tasks:

1. **addDress**: Adds a new dress to the inventory.
   - Extracts details such as style, size, color, availability, price, and description from the request body.
   - Creates a new dress record in the database.
   - Returns a success response with the newly added dress or an error message if the operation fails.

2. **deleteDress**: Deletes a dress using its ID.
   - Fetches the dress by `id` from the route parameters.
   - If found, deletes the dress from the database and sends a success message.
   - If not found, returns an error message.

3. **updateDress**: Updates details of an existing dress.
   - Locates the dress by `id` and updates its attributes, such as style, size, and availability.
   - Responds with the updated dress details or an error if the dress is not found.

4. **getAllDresses**: Retrieves all dresses in the inventory.
   - Fetches all dress records from the database.
   - Returns an array of dresses or an error message if retrieval fails.

5. **approveDress**: Approves a dress by setting its `approved` status to `true`.
   - Finds the dress by `id` and updates its approval status.
   - Returns the updated dress or an error if the dress is not found.

6. **getRevenueReport**: Calculates the total revenue generated from all dresses.
   - Sums up the prices of all dresses in the database.
   - Responds with the calculated revenue figure.

7. **setRentalPricing**: Defines daily, weekly, and monthly rental rates for a dress.
   - Finds the dress by `id` and updates its pricing attributes (e.g., `dailyRate`, `weeklyRate`, `monthlyRate`, `discount`).
   - Returns the updated dress with the new pricing information.

8. **calculateRentalCost**: Computes the rental cost based on the number of days.
   - Finds the dress by `id` and uses the rental days specified in the request body.
   - Applies the appropriate rate (daily, weekly, or monthly) and any applicable discount to determine the cost.
   - Returns the calculated cost.

---

### Admin Routes (`router.js`)

**Route Setup**: Each route is mapped to a corresponding function in the Admin Controller. The `authenticateJWT` middleware is used to secure these routes, allowing access only to authenticated users.

---

#### Routes Overview
- **POST `/dresses`**: Triggers `addDress`.
- **DELETE `/dresses/:id`**: Calls `deleteDress`.
- **PUT `/dresses/:id`**: Runs `updateDress`.
- **GET `/dresses`**: Retrieves all dresses using `getAllDresses`.
- **PUT `/dresses/:id/approve`**: Calls `approveDress`.
- **GET `/revenue-report`**: Fetches revenue data via `getRevenueReport`.
- **PUT `/dresses/:id/set-pricing`**: Sets pricing using `setRentalPricing`.
- **POST `/dresses/:id/calculate-cost`**: Calculates rental cost with `calculateRentalCost`.

The configured router is then exported for use in the main application.

---

### Admin Model (`admin.model.js`)

The **Admin Model** defines the structure for admin records in the database, containing attributes like:
- **admin_id**: A primary key that auto-increments.
- **email**: A unique field to store the admin’s email.
- **password**: Stores the hashed password for security.
- **role**: Defines the admin's role within the system.

The model is exported to be used throughout the application, particularly in the controller to manage admin data.

---

### Middleware (`middleware.js`)

Though not explicitly shown here, this file includes `authenticateJWT`, a crucial middleware function. It verifies JWTs in the request headers, ensuring that only authenticated users can access the protected admin routes.

---

### Summary of Functionalities
- **CRUD Operations**: Admins can add, update, delete, and view dresses in the inventory.
- **Approval & Revenue Reports**: Dresses can be approved, and revenue data can be generated and accessed.
- **Rental Pricing and Cost Calculation**: Admins can define and calculate rental costs based on duration and applicable discounts.
- **JWT Authentication**: All admin routes are secured, allowing only authenticated users to manage the inventory.



