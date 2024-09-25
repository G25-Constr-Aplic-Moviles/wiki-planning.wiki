# [Max 15 points] Architectural design

## 1. Microservices Architecture

| **Pattern** |Microservices Architecture |
|-------------|-----------------|
| **What**  | Each service (User, Restaurant, Analytics) operates independently, focusing on a specific functionality |
| **why**  | Provides flexibility for development and deployment, allowing independent scaling and isolated failure handling. |
| **direct implementation**  | User Microservice handles user authentication and profile management, also the restaurant Microservice manages restaurant data |

## 2. Repository pattern

| **Pattern** |Repository pattern |
|-------------|-----------------|
| **What**  | Abstracts data access logic, providing a layer between the business logic and the database. |
| **why**  | Keeps the business logic clean and independent of how data is retrieved, improving maintainability and testability. |
| **direct implementation**  | - The UserRepository abstracts how user data is stored and retrieved, also the RestaurantRepository handles restaurant data.|

## 3. Observer pattern

| **Pattern** |observer pattern |
|-------------|-----------------|
| **What**  | Tracks events or user actions asynchronously in the Analytics Microservice. |
| **why**  | Enables decoupled event handling, allowing the Analytics Microservice to respond to events like user visits or restaurant interactions. |
| **direct implementation**  | - When a user register that he visit a restaurant, an event is triggered and observed by the Analytics Microservice to update recommendations.