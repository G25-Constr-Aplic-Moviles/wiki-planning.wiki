# [Max 0 points] Business questions (BQs)

| **Functionality**                | **Description**                                               | **Category**                                   | **Business Questions (Solved)**                                                                                                      |
|----------------------------------|---------------------------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Nearby Restaurants               | Shows nearby restaurants using the phone's GPS                | Phone sensor, External service, Context-aware  | Type 1 + 3: What is the average loading time for the "Nearby Restaurants" feature? <br>Type 3: How often do users access the "Nearby Restaurants" feature? |
| History                          | Allows the user to see the history of visited restaurants      | Answers Type 2 questions                       | Type 2: How often does the user visit the same restaurant within a week? |
| Personalized Recommendations     | Suggests restaurants based on visit history                   | Smart feature                                  | Type 2: What characteristics do the most frequently chosen restaurants have? |
| User Authentication              | Registration and login via Auth0                              | Authentication                                | Type 3: How long does it take for a user to be required to authenticate to the application? |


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
| Representation |![Visión de arquitectura - Página 14](https://github.com/user-attachments/assets/d18e3c53-29b6-4415-8f33-16d6740a1235) |

The mobile app, built with Kotlin & Flutter, interacts with services like restaurant management, user history, and analytics via HTTP/HTTPS requests. Authentication is managed through Auth0. Each service connects to its respective Firebase database, ensuring separation of concerns and scalability.

Key services include the Restaurant-service (manages restaurant data), User-service (handles user profiles and information), History-service (tracks user interactions), and Analytics-service (provides data analysis). The services are hosted on different platforms like Heroku, Firebase, and Docker.

The system includes an Analytics front end for visualizing data insights, separate from the mobile app. Overall, the architecture ensures modularity, scalability, and secure interactions between the mobile app, backend services, and databases

## 2. Repository pattern

| **Pattern** |Repository pattern |
|-------------|-----------------|
| **What**  | Abstracts data access logic, providing a layer between the business logic and the database. |
| **why**  | Keeps the business logic clean and independent of how data is retrieved, improving maintainability and testability. |
| **direct implementation**  | - The UserRepository abstracts how user data is stored and retrieved, also the RestaurantRepository handles restaurant data.|
| Representation | ![Visión de arquitectura - Página 18](https://github.com/user-attachments/assets/0d69751f-fb29-48ae-a0ef-e68d77684baa) |

The diagram illustrates the Repository Pattern implemented in the application's architecture. In this pattern, the ApiService acts as the repository, centralizing all data operations related to fetching and posting data from various sources, such as a remote API. The ViewModel interacts with the ApiService to request or send data, like restaurant lists or user analytics, without needing to understand the internal details of how the data is retrieved or where it comes from. This abstraction allows for a cleaner separation of concerns, where the ViewModel focuses on preparing data for the UI, while the ApiService handles all the networking logic. The repository communicates with entities such as Restaurante, User, and Analytics, managing their respective data flows. This pattern makes the code more modular, maintainable, and testable by isolating the data access logic from the business logic.

## 3. Observer pattern
| **Pattern** | Observer Pattern |
|-------------|------------------|
| **What**    | Manages state changes and notifies observers in the application when data changes, facilitating reactive programming. |
| **Why**     | Allows for decoupled communication between components, enabling the UI to automatically update in response to changes in the underlying data model, such as restaurant listings or user preferences. |
| **Direct Implementation** | - When the restaurant list is updated, the `RestaurantListViewModel` notifies the UI through `LiveData`, allowing the view to refresh automatically with the new data. |
| Representation |![Visión de arquitectura - moviles secuencia (1)](https://github.com/user-attachments/assets/33655d0c-c0b4-4f38-a445-c780a345cd53) |

### Step-by-Step Explanation of the Sequence Diagram

* User Interaction:  
    The User initiates the process by performing an action, such as tapping a button to fetch restaurant data.  
    This action is represented by the message `Fetch Data`, indicating that the user wants to see the restaurant list.

* View Receives Action:  
    The View component receives the user action and is responsible for displaying the UI.  
    It calls the `fetchRestaurantList()` method on the ViewModel to request the restaurant data.

* ViewModel Processes Request:  
    The ViewModel receives the `fetchRestaurantList()` call. This is where the business logic resides, and it orchestrates the data fetching.  
    The ViewModel then calls the `GetRestaurantes()` method on the Data layer (API service) to retrieve the restaurant list.

* Data Layer Fetches Data:  
    The Data layer processes the request and retrieves the necessary data (the list of restaurants).  
    Once the data is fetched successfully, it returns the list back to the ViewModel.

* ViewModel Updates LiveData:  
    The ViewModel updates the LiveData (the observable data holder) with the fetched restaurant list.  
    This step is usually implicit in the sequence but is crucial for notifying observers (like the UI).

* View Updates UI:  
    The View observes the ViewModel for changes in the LiveData. When the restaurant list is updated, it triggers the `Update UI` action.  
    This means the UI will refresh to display the newly fetched list of restaurants to the user.


## 4. Singleton Pattern

| **Pattern** |singleton pattern |
|-------------|-----------------|
| **What**  | Ensures that only one instance of a particular class (e.g., Auth0 handler) is created across the application |
| **why**  | Prevents redundant object creation and ensures that global services have a single, consistent instance throughout the app |
| **direct implementation**  |- Only one instance of the Auth0Handler will be created to manage user authentication |
| Representation | ![Visión de arquitectura - Singleton](https://github.com/user-attachments/assets/80ba045e-9a95-4ac5-a71b-84903fda1f10) |

The SessionManager is implemented as a Singleton to ensure that there is only one instance responsible for managing the authentication token and other session data throughout the entire application. This is crucial because session data, such as the authentication token, needs to be consistently accessible from any part of the app without the risk of different instances holding conflicting versions of the token. By using the Singleton pattern, we ensure that SessionManager maintains a single source of truth, providing a centralized and efficient way to handle credentials and shared data. This also minimizes system resource usage by avoiding unnecessary multiple instances.

## 5. Facade Pattern

| **Pattern** | Facade pattern |
|-------------|-----------------|
| **What**  | Provides a simplified interface to interact with complex subsystems like backend microservices |
| **why**  | Simplifies the interaction between mobile apps and the backend, allowing the apps to interact with multiple services through one entry point (API Gateway). |
| **direct implementation**  |- The mobile apps send requests to the API Gateway, which forwards the request to the appropriate microservice (e.g., User, Restaurant, Analytics) |

The ApiService class is providing access routes to three different microservices, this is considered as facade. This is because we are grouping interactions with multiple subsystems (in this case, the different microservices) under a single simplified interface, which makes it easier to access those services without clients (other components of the application) needing to know the details of each microservice.

* Justification as a Facade:

Instead of having different parts of your application interact directly with the three microservices individually, ApiService provides a unique and centralized interface that handles all interactions with those services.

This simplifies the work for the rest of the application, as they don’t need to know how to access each microservice or manage their different implementations.

* Hiding complexity:

Clients don’t need to worry about the details of how each microservice handles requests or responses (for example, authentication, data formats, or specific routes). ApiService abstracts this and offers a unified interface that exposes the methods clients need.

## 6. MVVM (Model-view-viewmodel)

| **Pattern** | Facade pattern |
|-------------|-----------------|
| **What**  | Separates the UI (View) from the business logic (ViewModel) and data (Model), improving the separation of concerns |
| **why**  | Makes the app easier to maintain and test by decoupling UI logic from the business logic and data sources |
| **direct implementation**  | - The ViewModel retrieves restaurant data from the RestaurantRepository and displays it in the View |
| Representation | ![Visión de arquitectura - Página 15](https://github.com/user-attachments/assets/fdd50fd5-e949-4065-8b39-23f560d1cf4b) |

The diagram illustrates the architecture of the MVVM (Model-View-ViewModel) pattern to display the details of a restaurant. The View (RestaurantDetailView) represents the user interface, responsible for showing relevant information and receiving user interactions, such as button clicks. This View communicates with the ViewModel (RestaurantDetailViewModel) through a process called Data Binding, which allows the interface to automatically update when the data changes in the ViewModel.

The ViewModel acts as an intermediary between the View and the Model, managing the presentation logic and serving as a data bridge. In this case, the ViewModel exposes two properties: restaurant and menuItems, which contain the details of the restaurant and its menu, respectively. These data are obtained from the Model, where the entities RestaurantModel and MenuItemModel are stored, managing the data logic. The ViewModel retrieves these data through methods like fetchRestaurantDetails() and fetchMenuItems().

Finally, the data handled by the Model is accessed by the ViewModel, allowing the View to efficiently and reactively display the information without having a direct relationship with the data. In this way, the diagram clearly shows the separation of responsibilities in each component of the MVVM architecture, ensuring a clear and decoupled data flow.

this is an specific example for one of the views. it is expected to do the same with all the views for the sprint

# [Max 0 points] List of implementedfeatures (IF)

| **Feature Name**                | **Description**                                               | **Context**                                   | **Use Case**                                                                                                      |
|----------------------------------|---------------------------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Nearby Restaurants               | Allows users to find nearby restaurants using their phone's GPS                | Phone sensor, External service, Context-aware  | Users want to quickly find restaurants near their current location using the "Nearby Restaurants" feature.  |
| Restaurant Visit History         | Displays a list of restaurants that the user has previously visited              | Answers Type 2 questions  | Users want to review restaurants they have visited in the past, categorized by date. |
| Personalized Recommendations     | Provides restaurant suggestions based on the user's visit history and preferences | Smart feature | Users want personalized restaurant suggestions based on their preferences and previous visits. |
| User Authentication              | Allows users to register, log in, and access the app through secure authentication (Auth0) | Authentication  | Users must authenticate to access certain features in the app, like saving restaurant preferences or leaving reviews. |

# Links to repositories

[Flutter app](https://github.com/G25-Constr-Aplic-Moviles/flutter-app)

[Kotlin app](https://github.com/G25-Constr-Aplic-Moviles/kotlin-app)

[analytics service](https://github.com/G25-Constr-Aplic-Moviles/analytics-service)

[user service](https://github.com/G25-Constr-Aplic-Moviles/user-service) 

[Restaurant service](https://github.com/G25-Constr-Aplic-Moviles/restaurant-service)

all services are on the cloud, theres no need to run it local

# Ethics component

https://www.youtube.com/watch?v=nN0K5wa3xgA

# Contributions

https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/Sprint-2-‐-Contributions


