# [Max 5 points] Analytics  pipeline (AP)

For the data pipeline, because of faster development purposes and as we are developing our first version of our app we decided to use a batch data pipeline. This will allow us to control the quality and integrity of the data we will use analysis.

- **Data Source:** We will use Firebase as our main data base system to storage the raw data (and formated data).
- **Ingestion and integration:** Following the previous layer we will use Firebase Rest API.  
- **Storage Layer:** Once raw data is processed, we will storage again in Firebase (NoSQL) as this provides us non-reltional document form storage.
- **Processing/Computation:** Python scripts (Pandas) will be our main tool for processing and computing data.
- **Presentation layer:** Tableau will show all the graphics needed.

![datapipeline drawio](https://github.com/user-attachments/assets/33b0080f-8dd6-4b20-8feb-046b8985f699)

# [Max 15 points] Architectural design (AD)

In our system (GastroAndes), we require a combination of architectural and design patterns, including Microservices Architecture, Repository, Observer, Singleton, Facade, and MVVM, to create a scalable, maintainable, and flexible infrastructure. These patterns help ensure clear separation of concerns, enhance modularity, and streamline communication between components. By organizing the system this way, we improve the times of development, testing, and scalability, while also enabling efficient event handling, data management, and user interaction through well-structured services and interfaces.

To understand the architectural design, first, we will explain each of the patterns that we will use and a direct implementation in GastroAndes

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

## 4. Singleton Pattern

| **Pattern** |singleton pattern |
|-------------|-----------------|
| **What**  | Ensures that only one instance of a particular class (e.g., Auth0 handler) is created across the application |
| **why**  | Prevents redundant object creation and ensures that global services have a single, consistent instance throughout the app |
| **direct implementation**  |- Only one instance of the Auth0Handler will be created to manage user authentication |

## 5. Facade Pattern

| **Pattern** | Facade pattern |
|-------------|-----------------|
| **What**  | Provides a simplified interface to interact with complex subsystems like backend microservices |
| **why**  | Simplifies the interaction between mobile apps and the backend, allowing the apps to interact with multiple services through one entry point (API Gateway). |
| **direct implementation**  |- The mobile apps send requests to the API Gateway, which forwards the request to the appropriate microservice (e.g., User, Restaurant, Analytics) |

## 6. MVVM (Model-view-viewmodel)

| **Pattern** | Facade pattern |
|-------------|-----------------|
| **What**  | Separates the UI (View) from the business logic (ViewModel) and data (Model), improving the separation of concerns |
| **why**  | Makes the app easier to maintain and test by decoupling UI logic from the business logic and data sources |
| **direct implementation**  | - The ViewModel retrieves restaurant data from the RestaurantRepository and displays it in the View |