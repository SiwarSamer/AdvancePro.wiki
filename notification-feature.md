# Notification feature Overview
The notification feature is designed to handle user notifications within an application. This includes creating, retrieving, and deleting notifications, which are stored in a SQL database and managed through Express routes. Sequelize is used as the ORM to interact with the database.

## Folder and File Structure
The system is organized into the following folders:

src/modules/notifications/: Contains the routes and controllers for handling notification requests.
src/db/models/: Contains Sequelize model definitions for the notifications.
migrations/: Stores migration files that define how tables (in this case, notifications) are created and structured in the database.
Detailed Breakdown
### 1. notificationsRoutes.js
This file defines the routes (or endpoints) used to interact with the notification system:

GET /notifications/: Retrieves all notifications.
GET /notifications/:id: Retrieves a specific notification by its ID.
POST /notifications/: Creates a new notification.
DELETE /notifications/:id: Deletes a notification by its ID.
Each route calls a respective function in the controller (notificationsController.js) to perform the actual operations.

### 2. notificationsController.js
This file contains the logic for each route, including connecting to the database via the Sequelize model to perform CRUD operations.

Get All Notifications: Queries the database to retrieve all notification records.
Get Notification by ID: Fetches a single notification record using the notification's ID. If the notification doesn’t exist, an error is returned.
Create Notification: Inserts a new notification record into the database. It validates that required fields (notification_type, message, and userId) are provided. If validation fails, a specific error message is returned.
Delete Notification by ID: Deletes a notification based on its ID. If the ID doesn’t match any record, an error is returned.
Error handling is included for each function to provide meaningful responses in case of failures.

### 3. Migration: 20241102000000-create-notifications.js
This migration file defines the structure of the notifications table in the database:

Fields:

id: Primary key, automatically increments.
title: The title of the notification.
message: The content of the notification.
userId: Foreign key linking the notification to a specific user.
read: A boolean flag indicating whether the notification has been read.
createdAt and updatedAt: Timestamps for when the notification was created and last updated.
Foreign Key Constraints: The userId field references the users table and includes a CASCADE delete option, meaning if a user is deleted, their associated notifications will also be removed.

The migration file has up and down functions:

up: Runs the migration and creates the notifications table with all specified fields.
down: Reverts the migration, dropping the notifications table.
### 4. Sequelize Model: notification.model.js
The Notification model represents the notifications table and defines the fields and data types used by Sequelize to manage notifications in the database.

Fields:

notification_id: The primary key of the notification.
userId: Links the notification to a specific user.
notification_type: An ENUM field that restricts notification types to predefined values (e.g., order_status, recommendation).
message: The content of the notification.
created_at: Timestamp indicating when the notification was created.
is_read: A boolean indicating if the notification has been read.
Options:

tableName: Explicitly set to 'notifications' to match the migration.
timestamps: Disabled, as custom timestamp fields (created_at and is_read) are used instead of Sequelize’s default createdAt and updatedAt.
Usage Summary
To interact with the notification system:

Fetch All Notifications: Use GET /notifications to retrieve all notifications.
Fetch a Notification by ID: Use GET /notifications/:id to retrieve a single notification based on its unique ID.
Create a Notification: Use POST /notifications with the required fields (notification_type, message, and userId) to create a new notification.
Delete a Notification by ID: Use DELETE /notifications/:id to delete a specific notification by its ID.
