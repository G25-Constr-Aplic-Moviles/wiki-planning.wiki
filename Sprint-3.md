# DISCLAIMER:

Now we are a group of 5 members, our partner Daniel Reales is not a group member anymore. All members of the group accepted the decision and also we discuss it with him and teacher camilo

## a. List all the features that you will deliver in this sprint (including those that you already had in Sprint 2)

* **User log In:** Allow the user to log in the GastrAandes app.
* **User register:** Allow the user to register in the GastroAndres app with valid name, valid email and valid password.
* **restaurant list:** Allow the user to view a list of restaurants that are registered in the application.
* **Navbar:** Allow the user to visit the main page (restaurant list), visit history and logout with a navbar
* **Nearby restaurants (context aware)**: Allow the user to see the nearby restaurants (less than a kilometer range) and his actual location
* **Restaurant detail**: See the detail of a restaurant and allow the user to mark it as visited
* **User history**: Allow the user to see the restaurant he has visited whitin a date range and restaurant filter
* **Personalized recommendations**: Allow the user to see specific restaurants that he might like based on historic preferences ( Flutter )
* **Token persistance:** Token persistence so the user don't have to log in every time you enter the application
* **Create reviews:** Allow the user to create reviews on specific restaurants (Kotlin)
* **See user reviews:** Allow the user to read the reviews other users have done on specific restaurants (Kotlin)

## b. Specify what are your BQs for this sprint

| Business question |  type of question | Student |
|-------------|-------------|-------------|
| How often do the students read the reviews put by the users? |  Type 3 | Juan David Orduz         | 
|What are the top 5 highest rated restaurants?   |  Type 4 | Henry Santiago Antolinez | 
|  How many restaurants are there per type of cuisine?    | Type 2  | Sebastián Murcia Gómez   | 
|  How often do users use the "Route to a restaurant" feature?    | Type 3  | Santiago Rodriguez Cruz  | 
| What is the most visited restaurant by all the users? | Type 4 | Juan David Martínez | 


## c. Specify what is your eventual connectivity strategy(ies)

### 1. Kotlin (Juan David Orduz, Henry Santiago Antolinez)

[Detailed explanation of each ECn for kotlin](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/ECn-Kotlin)

### 2. Flutter

[Detailed Explanation of ECns for Flutter](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/ECn-Flutter)

## d. Specify what is your local storage strategy(ies)

### 1. Kotlin (Juan David Orduz, Henry Santiago Antolinez)

The `SessionManager` class implements a basic session management strategy for our Android app using **SharedPreferences**. This approach enables **persistent user sessions**, so that users don’t have to re-authenticate each time they open the app. Instead, the app checks if a valid authentication token exists and, if so, automatically logs the user in. If the token is expired, the user is prompted with a message indicating the session has expired, requiring them to log in again.

#### Code Overview: SessionManager

The `SessionManager` class is implemented as an `object`, making it a **singleton** in Kotlin. So that can be accessed globally. This is useful for managing a single, consistent session across the application.

#### Components

1. **PREF_NAME**: Defines the name of the SharedPreferences file (`GastroAndesPrefs`).

2. **KEY_AUTH_TOKEN**: A key used to store and retrieve the authentication token from SharedPreferences.

3. **sharedPreferences**: A reference to the SharedPreferences instance used to interact with stored data.

#### Methods

1. **`init(context: Context)`**:
   - Initializes the `SessionManager` with the app’s context. It must be called before using other methods.
   - `getSharedPreferences(PREF_NAME, Context.MODE_PRIVATE)` returns a SharedPreferences instance.
   - `MODE_PRIVATE` restricts file access to the app only.

2. **`saveAuthToken(token: String)`**:
   - Stores the authentication token in SharedPreferences.
   - `sharedPreferences.edit()` creates a SharedPreferences editor for write operations.
   - `putString(KEY_AUTH_TOKEN, token)` sets the `authToken` key with the provided token.
   - `.apply()` saves the token asynchronously, without blocking the main thread.

3. **`getAuthToken(): String?`**:
   - Retrieves the stored authentication token.
   - Returns `null` if no token is saved, allowing the app to detect if a token exists for automatic login.

4. **`clearAuthToken()`**:
   - Removes the authentication token from SharedPreferences.
   - `remove(KEY_AUTH_TOKEN).apply()` deletes the token asynchronously.

#### How Automatic Login Works

The token stored in SharedPreferences enables automatic login without requiring the user to re-enter credentials. Here’s how the process works:

1. **App Initialization**:
   - When the app launches, it calls `SessionManager.getAuthToken()` to check for an existing token.
   - If `getAuthToken()` returns `null`, there’s no saved token, so the app shows the login screen.

2. **Token Validation**:
   - If a token exists, the app validates it by making a request to the backend API with the token in the request header.
   - If the token is valid, the user is logged in automatically.

3. **Expired or Invalid Token**:
   - If the backend indicates that the token is expired, the app shows the message **"Sesión expirada, por favor inicia sesión."**
   - The app calls `SessionManager.clearAuthToken()` to remove the expired token from SharedPreferences.
   - The user is redirected to the login screen to re-authenticate.

4. **Login and Token Storage**:
   - Upon successful login, the backend provides a new token.
   - The app saves this token using `SessionManager.saveAuthToken(token)`, allowing future sessions to start with automatic login until the token expires or is cleared.

#### Benefits of this Strategy

1. **Seamless User Experience**: Users don’t have to log in every time they open the app, as long as the token remains valid.
2. **Session Persistence**: The authentication token persists across app restarts, even after closing the app.
3. **Automatic Token Validation**: Token validity is checked each time the app launches.
4. **Simple Implementation**: SharedPreferences is lightweight and efficient for storing small data like an authentication token.

#### Code´s Snippets and App´s Messages

![image](https://github.com/user-attachments/assets/02c067c6-3399-4395-85e2-cf5c17dd4b9c)

![image](https://github.com/user-attachments/assets/5be019cb-3775-43b3-9586-5cb799edeebc)


### 2. Flutter

### Shared preferences to store user authentication information
Users in the system have three key fields that are essential for the authentication and authorization process: the ID, the token, and its expiration date. These parameters are used during the login process and for retrieving data such as restaurants and visit history, among others. Therefore, it is crucial to store this information when the user logs into the application. For this purpose, the `TokenManager` class is provided as shown below:

![TKManager1](https://github.com/user-attachments/assets/671cb238-adbe-4634-810d-657820b83567)
![TKManager2](https://github.com/user-attachments/assets/997fe809-a3ea-4884-83e0-a63334cc8b45)

### Main Components:
#### Singleton Pattern:
- **_instance**: A static instance of `TokenManager`.
- **factory constructor**: Returns the single instance of `TokenManager`.
- **_internal constructor**: Private constructor used to initialize the single instance.

#### Methods to Retrieve Data:
- **get token**: Returns the token stored in `SharedPreferences`.
- **get userId**: Returns the user ID stored in `SharedPreferences`.
- **get expireAt**: Returns the token's expiration date as a `DateTime` object.

#### Method to Set Data:
- **setToken**: Stores the token, user ID, and expiration date in `SharedPreferences`.

#### Method to Clear Data:
- **clear**: Removes the token, user ID, and expiration date from `SharedPreferences`.

The reason for using Shared Preferences is its simplicity and efficiency. It is currently used to autologin when the user has logged in before and the token has not yet expired. It is also passed as a parameter for services such as history, as shown below.

![history](https://github.com/user-attachments/assets/7409c4fb-0a14-4203-b139-a70046fafe9e)


## e. Specify what is your multi-threading strategy(ies)

### 1. Kotlin (Juan David Orduz, Henry Santiago Antolinez)

#### **user authentication:** 

The checkUserAuthentication() function in the code employs a multithreading strategy by using coroutines in Kotlin, specifically with CoroutineScope and the Dispatchers.IO. This function checks if there’s a valid authentication token by making a network request in the background. This prevents blocking the main (UI) thread, enhancing user experience by avoiding delays and ensuring the app remains responsive.

   * **CoroutineScope and Dispatchers.IO:** Dispatchers.IO is used to run the network operation on an input/output thread, optimized for tasks such as network requests. CoroutineScope launches a new coroutine to handle the task asynchronously.

  * **withContext(Dispatchers.Main):** After receiving a response, the coroutine switches to Dispatchers.Main to safely update the user interface. This allows for redirecting the user without freezing the UI.

|![image](https://github.com/user-attachments/assets/2567deea-491d-428c-bbb0-12fb97aa82c1)|
|-----------|
|This code snippet is the function called checkUserAuthentication() that verifies if a user is authenticated based on a stored token|

**Main steps that explain the multithreading strategy:**
 
   * Token Check: It retrieves the authentication token using SessionManager.getAuthToken().

   * Token Validation in Background: If a token exists, a coroutine (CoroutineScope(Dispatchers.IO).launch) is started to handle the network request in a background thread, avoiding blocking the UI.

   * Network Request: Within the coroutine, it attempts to fetch the user information from an API (RetrofitInstance.usersApi.getUserInfo) using the token.

If the request is successful, it switches to the main thread (withContext(Dispatchers.Main)) to show a "User authenticated" message using Toast.

#### ApiService

The ApiService interface in the code employs a multithreading strategy by using suspend functions in Kotlin, specifically designed for coroutine-based concurrency. These functions handle network requests asynchronously, preventing the main (UI) thread from being blocked. This strategy enhances user experience by ensuring the app remains responsive during network operations.

Suspend Functions: The suspend keyword in Kotlin allows functions to pause and resume without blocking threads. When called within a coroutine, suspend functions execute asynchronously, optimizing performance for tasks such as network requests.

Non-Blocking and Concurrency-Friendly: Each suspend function can perform long-running tasks (like network requests) without blocking the thread, making it an efficient way to handle concurrency in the app.

|![image](https://github.com/user-attachments/assets/a0a47219-3ada-4045-ab9b-922a54c10687)|
|-----------|
|This code snippet shows the ApiService interface, where various suspend functions define asynchronous network requests|

### 2. Flutter (Juan David Martínez, Sebastián Murcia, Santiago Rodríguez)

As Flutter does not have multi-threading tools because of its nature, we used concurrency strategies for solving problems related to it.

#### **Register and login service:**

When the user wants to register to our app or wants to login to the application, we implemmented async functions that can handle the responses from the server and validations that we do to the values that are received from the login or register form.

For instance, here is the code related to the login page:

_services/user_service.dart_

![image](https://github.com/user-attachments/assets/bf657923-79af-48a6-8db9-31ae7400d1f1)

As you can see we use the "await" reserved word to indicate that we need to wait for a response from the server when the POST request is made. Depending on the response retrieved a token is assigned to the user or not.

Also, when we want to do validations inside our code we use the async functions in order to not block the app while is doing them. This strategy is used both in the login and register. Here is an example of the register page:   

_viewmodels/RegisterViewModel.dart_

![image](https://github.com/user-attachments/assets/7f0f4470-f276-461c-aca4-b5d471582c94)

Here we define a "register" function that returns a Future<> type data that indicates a promise and the "async" reserved word. This help us to execute that code in an asynchronus way and let the app to execute without blocking it.

#### **Usage of microservices endpoints:**   

We have a few microservices running in cloud and responses from them are not immediate so we need to wait for their response and not block our app so that is why we use async functions.

_services/api_service.dart_

![image](https://github.com/user-attachments/assets/c8df1235-464e-443b-a219-97ac9669cf5a)

We implemmented a service that call all the required endpoints exposed by the microservices and are called in an asynchronus way as showed in the previous image. It shows two calls made with async functions "fetchRestaurants" and "fetchRecommendedRestaurants" which await for the responses from the endpoints. 

## f. Specify what is your caching strategy(ies)

### 1. Kotlin (Juan David Orduz, Henry Santiago Antolinez)

#### Implementing LRU Cache for Restaurant Data in GastroAndes App

Ensuring quick access to data while minimizing network requests is crucial in gastroAndes. One effective strategy to achieve this is using an LRU (Least Recently Used) cache. This cache mechanism stores data and evicts the least recently accessed items when it reaches its capacity, ensuring that frequently accessed data is readily available.

Why LRU Cache?
The LRU cache helps improve the user experience by:

  * Minimizing network usage: Reduces the need to fetch data from the server repeatedly.
  * Enhancing offline support: Allows users to view cached data when the internet is not available.
  * Improving load times: Accessing data from local memory is faster than making network calls.

Implementation in RestaurantListViewModel:

In the RestaurantListViewModel, we check for network connectivity. If connected, we fetch the restaurant list from the server. If not, we attempt to load the data from the cache.

![image](https://github.com/user-attachments/assets/0ac9e066-8abf-41f2-8cf9-2d1d58beddad)

The RestaurantCache class is responsible for managing the LRU cache. It stores and retrieves restaurant data.

![image](https://github.com/user-attachments/assets/cc08a6a4-8e21-43c9-8f71-d81a7e39bac7)

In general terms The GastroAndes app improves performance and user experience by using an LRU cache for restaurant data. The app first checks for an internet connection; if unavailable, it loads data from the cache and displays it. If connected, it fetches data from the server and stores it in the cache for future offline access. This strategy reduces server load, minimizes network requests, and ensures faster data retrieval. Future enhancements could include implementing cache expiry mechanisms for updated information and fine-tuning the cache size to align with app requirements. This integration provides a better experience, allowing users to access data even with limited connectivity.

### 2. Flutter

#### restaurant location cache

The idea is to cache nearby restaurant data so that it can be displayed even if the user loses internet connection at some point. We save the last 20 nearby restaurants and use them when there is no connection available.
![image](https://github.com/user-attachments/assets/abccfa66-6d58-45c3-a880-8b096a96e370)
![image](https://github.com/user-attachments/assets/57efe318-6175-43a6-8d17-a89fc280312d)

Implementation

The way its done is by using a **online first then offline permanent cache strategy**. If possible,we fetch the location from the restaurant service as usual and we store it locally in a json file along the process of loading the markers themselves. Then,for any connectivity issues we have as fallback the cached marker data so it doesnt interrupt functionality.The benefits of doing online first is that we can guarentee updated data in our cached info.

#### map image cache

This is a online first then offline cache strategy which serves mostly as a failsafe for the map render. This is important because the map is created from an external service so it is prone to failure in scenarios where internet connection might falter.

![image](https://github.com/user-attachments/assets/e13c1071-7fc4-4434-bacb-8880f6a7873d)

The way it works its that on map creation, a snapshot is taken before even the markers are placed and this snapshot is used for offline scenarios.This snapshot is relative to the user location, since the feature asks before anything GPS permission, so its guarenteed to have a reasonable degree of recency.

# [Contributions](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/Sprint-3-‐-Contributions)

# [Ethics video](https://www.youtube.com/watch?v=C4ejr1pN0zM)
