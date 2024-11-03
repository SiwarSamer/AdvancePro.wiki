

### Review Module Documentation

---

#### 1. Router Setup (`review.routes.js`)
The **Review Router** is responsible for handling HTTP requests related to reviews within the rental application.

- **Router Initialization**: A new instance of `express.Router()` is created to define and manage routes specifically for reviews.
- **Route Definitions**:
  - **POST /**: This route is used to add a new review. It invokes the `addReview` function from the Review Controller.
  - **GET /:rental_id**: This route retrieves all reviews associated with a specific rental, identified by `rental_id`. It uses the `getReviews` function from the Review Controller.
- **Exporting the Router**: The configured router is exported and can be integrated into the main application to form part of the overall routing architecture.

---

#### 2. Review Controller (`review.controller.js`)
The **Review Controller** handles the business logic for adding and retrieving reviews, using the Review model to interact with the database.

**a. Adding a Review (`addReview` Function)**
- **Input Validation**: The function checks if all required fields (`user_id`, `rental_id`, `rating`) are present. If any of these are missing, it responds with a `400 Bad Request` status and an appropriate error message.
- **Creating a Review**: The `Review.create()` method is used to insert a new review into the database. The function accepts an object containing the review details.
- **Response Handling**:
  - On successful creation, a `201 Created` status is returned, along with a success message.
  - If an error occurs (such as a database issue), the error is caught, and a `500 Internal Server Error` status is sent, accompanied by the error message.

**b. Fetching Reviews (`getReviews` Function)**
- **Input Validation**: The function ensures the `rental_id` parameter is provided. If not, it returns a `400 Bad Request` status.
- **Querying Reviews**: The `Review.findAll()` method is used to retrieve all reviews related to the specified `rental_id` using Sequelize’s query capabilities.
- **Response Handling**:
  - If no reviews are found, a `404 Not Found` status is returned with an appropriate message.
  - If reviews are successfully retrieved, a `200 OK` status is sent, along with the list of reviews in JSON format.
  - If an error occurs during the query, the error is caught, and a `500 Internal Server Error` status is returned with the error message.

---

### 3. Functionality Summary

- **Adding Reviews**: Users can post reviews that include a `user_id`, `rental_id`, a `rating`, and optional comments. These reviews are saved in the database for future access.
- **Retrieving Reviews**: Users can fetch reviews for a particular rental by providing the `rental_id`. This allows potential renters to read feedback from other users about their experiences.
- **Error Handling**: Comprehensive error handling is implemented to provide meaningful responses to users, whether due to missing input fields or internal database issues.

---

### Conclusion
The review management system adds value to the rental application by enabling user feedback, which can guide other users in making informed choices. The router and controller design follow Express.js best practices, ensuring the code remains clean, organized, and maintainable. This structure supports efficient handling of review-related operations and promotes a user-friendly experience.