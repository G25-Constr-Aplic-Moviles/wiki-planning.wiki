# Sprint 4

## [Max 10 points] Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data

The value proposition of GastrAandes is to provide a personalized and convenient dining experience for users while offering restaurants an effective marketing platform. The app simplifies the process of discovering dining options with features like secure authentication, nearby restaurant suggestions, detailed listings, user reviews, and personalized recommendations based on preferences. These features enhance user satisfaction and foster community engagement.

GastrAandes addresses key business questions, such as understanding user behavior, identifying popular restaurants, and analyzing feature engagement, to continuously improve its offerings. The freemium revenue model ensures accessibility, with additional revenue from premium features, promoted listings, and affiliate partnerships. Data collected, including user interactions, locations, and reviews, refines recommendations and informs restaurant trends.

By combining these elements, GastrAandes delivers value to users through tailored experiences and to restaurants by increasing visibility and customer reach, creating a mutually beneficial ecosystem.

## [Max 40 points] Design, implement and justify micro-optimization strategies within the app. For this you have to first evaluate the performance using the profiling tool before  the  micro-optimization  implementation,  then  implement  the  optimization, finally use the profiling tool again to test the modified feature

[ micro-optimizations Kotlin ](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/Micro-optimizations-Kotlin)

[ micro-optimizations flutter ](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/Micro-optimizations-flutter)

## List all the functionalities and design details that you implemented for this sprint

### a. List all the features that you will deliverin this sprint
* **User log In:** Allow the user to log in the GastrAandes app. (Sprint 2)
* **User register:** Allow the user to register in the GastroAndres app with valid name, valid email and valid password. (Sprint 2)
* **Restaurant list:** Allow the user to view a list of restaurants that are registered in the application. (Sprint 2)
* **Navbar:** Allow the user to visit the main page (restaurant list), visit history and logout with a navbar (Sprint 3)
* **Nearby restaurants (context aware)**: Allow the user to see the nearby restaurants (less than a kilometer range) and his actual location (Sprint 3)
* **Restaurant detail**: See the detail of a restaurant and allow the user to mark it as visited (Sprint 2)
* **User history**: Allow the user to see the restaurant he has visited whitin a date range and restaurant filter (Sprint 3)
* **Personalized recommendations**: Allow the user to see specific restaurants that he might like based on historic preferences ( Flutter ) (Sprint 3)
* **Token persistance:** Token persistence so the user don't have to log in every time you enter the application (Sprint 2)
* **Create reviews:** Allow the user to create reviews on specific restaurants (Kotlin) (Sprint 3)
* **See user reviews:** Allow the user to read the reviews other users have done on specific restaurants (Kotlin) (Sprint 3)
* **Restaurant menu list:** Allow the user to view a list of the dishes a restaurant has to offer (Kotlin - Flutter) (Sprint 3)
* **Dish detail:** See the detail of a restaurant´s dish, icluding it´s name, price, description and a image (Kotlin - Flutter) (Sprint 4)
* **Restaurant Discounts:** See which restaurants have a type of discount(Flutter) (Sprint 4)
* **Dish list** List all the dishes in the system (Sprint 4)
* **Likes/Dislikes system:** For a selected dish the user can like or dislike the dish and can see the reccomendation percentage of it. (Flutter) (Sprint 4)

## b. Specify what are your BQs for this sprint
| Business question |  type of question | Student |
|-------------|-------------|-------------|
| What is the average loading time for the detail of a menu item? |  Type 1 | Juan David Orduz         | 
| What is the most expensive dish in a restaurant?  |  Type 2 | Henry Santiago Antolinez | 
| What are the 5 most expensive dishes? What are the 5 cheapest dishes? What are the dishes of the restaurant with the most dishes?  | Type 2 | Sebastián Murcia Gómez  | 
| Which restaurant categories most frequently go into discounts?  | Type 4| Santiago Rodriguez Cruz | 
| Which dish is the most liked by the users? | Type 4 | Juan David Martínez | 

## c. Specify what is your eventual connectivity strategy(ies)
[Detailed explanation of each ECn for kotlin (Juan David Orduz, Henry Santiago Antolinez)](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/ECn-Kotlin)

[Detailed Explanation of ECns for Flutter](https://github.com/G25-Constr-Aplic-Moviles/wiki-planning/wiki/ECn-Flutter)

## d. Specify what is your local storage strategy(ies)

#### 1. Kotlin (Juan David Orduz, Henry Santiago Antolinez)

The **local storage strategy** for the GastroAndes app in this Sprint 4 integrates multiple mechanisms to manage session data, temporary in-memory data, and persistent information for a smooth and efficient user experience. Specifically to store the data of the restaurant Items of a restaurant

##### Local Storage Strategies in GastroAndes

The app employs **SharedPreferences**, **in-memory LiveData**, and **Intent extras** to store and pass data across activities and during the app’s lifecycle. Additionally, **on-demand image fetching** without caching is used for visual assets.


##### Components

1. **SharedPreferences for Persistent Data**:
   - **DishDetailActivity** uses SharedPreferences (`GastroAndesPrefs`) to store the selected dish details (`SELECTED_DISH_KEY`). This approach ensures persistence, allowing users to retrieve the last viewed dish even after restarting the app.
   - This mechanism acts as lightweight storage for specific data, ensuring quick access without backend calls.

2. **In-Memory Data Using LiveData**:
   - The `RestaurantMenuViewModel` manages a list of menu items in `MutableLiveData`. The data is retained in memory throughout the activity lifecycle, supporting instant updates to the UI when sorting or filtering is applied.
   - This strategy avoids redundant API calls by caching menu data temporarily, improving performance.

3. **Intent Extras for Temporary Data**:
   - Activities such as `RestaurantMenuActivity` and `DishDetailActivity` pass restaurant or dish-specific information (e.g., name, price, and image URL) through intent extras. This approach is suitable for short-lived data that doesn’t need persistence beyond navigation.

4. **Dynamic Image Fetching Without Caching**:
   - Both `RestaurantMenuActivity` and `RestaurantMenuAdapter` fetch images from URLs on demand using coroutines. While this ensures the latest data is displayed, it lacks a caching strategy, leading to potential performance drawbacks.


##### Methods

1. SharedPreferences Storage in `DishDetailActivity`
- **Storing Data**:
  - The selected dish is serialized using Gson and stored in `SharedPreferences` under `SELECTED_DISH_KEY`.
- **Retrieving Data**:
  - If SharedPreferences contains data, it is deserialized and displayed. If not, data is fetched from intent extras.
- **Fallback**:
  - This dual strategy ensures robustness by handling cases where SharedPreferences might not have valid data.

2. LiveData in `RestaurantMenuViewModel`
- The `menuItems` property caches menu data for immediate access during filtering or sorting operations.
- This improves responsiveness and minimizes backend requests during a single session.

3. Intent Data Passing
- Intent extras facilitate seamless transitions between activities while carrying necessary data.

4. On-Demand Image Loading
- Images are fetched using coroutines in both activities and adapters. The lack of caching implies that every reload requires a fresh fetch, which may degrade user experience in low-bandwidth scenarios.


##### Benefits of this Strategy

1. **SharedPreferences for Persistence**:
   - Ensures selected dish details are available across app sessions.
   - Lightweight and efficient for storing small data.

2. **LiveData for In-Memory Caching**:
   - Enables fast, real-time updates to the UI for better user interaction.

3. **Intent Data for Navigation**:
   - Simplifies temporary data transfer between activities without persistence overhead.

4. **Image Fetching for Freshness**:
   - Ensures the latest visual data is displayed but lacks offline capabilities.

##### Code´s Snippets
![image](https://github.com/user-attachments/assets/c6f34e4b-9452-4633-93fb-e47753a43205)

![image](https://github.com/user-attachments/assets/1f95dfb1-8247-4bf7-a5f9-9ae3b9a5dda0)


#### Flutter

The mechanisms used for local storage were:

* **Shared Preferences:** Using this system the login user id, token and expiration of the token were saved, this in order to automatically log in when the token is current. The records shown in the list of restaurants and dishes of the restaurants were also saved.

![image](https://github.com/user-attachments/assets/2046d043-e64e-42ef-aadc-7e87ecaf4952)

The previous image shows one of the uses of shared preferences. In this case, the _cacheMenus function saves the information of the different dishes that were obtained, this in order to contribute to the cache strategy implemented for the feature of listing dishes.

The principle is the same for all other shared preferences implementations: You get the data and the instance of shared preferences and add the structured data using that instance.

## e. Specify what is your multi-threading strategy(ies)
#### 1. Kotlin (GastroAndes)

##### **Image Loading**

The `loadImageFromUrl()` function employs a multithreading strategy using Kotlin coroutines, leveraging `Dispatchers.IO` for network operations and `Dispatchers.Main` for UI updates. This ensures that image loading from external URLs happens in the background, preventing blocking of the main (UI) thread and enhancing responsiveness.

   * **CoroutineScope and Dispatchers.IO:**  
     Network requests for fetching images are executed on a background thread optimized for input/output operations. This ensures efficient handling of long-running tasks like downloading images.

   * **withContext(Dispatchers.Main):**  
     After the image is fetched, the coroutine switches to the main thread to update the `ImageView` with the downloaded bitmap, adhering to Android's restriction for UI updates.

|![image](https://github.com/user-attachments/assets/93438aaf-7788-43d4-9cc0-8ab7a7cf4dcb)|
|-----------|
|This code snippet shows the `loadImageFromUrl()` function, which fetches images asynchronously using coroutines.|

###### Main steps that explain the multithreading strategy:
1. **Launch Coroutine:**  
   A coroutine is launched using `lifecycleScope.launch(Dispatchers.IO)` in activities or adapters to handle the image-fetching task asynchronously.

2. **Network Request in Background:**  
   The HTTP connection (`HttpURLConnection`) downloads the image in the background using `Dispatchers.IO`.

3. **Switch to Main Thread for UI Update:**  
   Once the image is fetched and decoded, `withContext(Dispatchers.Main)` is used to update the `ImageView` on the main thread.

---

##### **Menu Data Loading**

The `loadMenuItems()` function in the `RestaurantMenuViewModel` uses a multithreading strategy with `viewModelScope` and `Dispatchers.IO`. This ensures that fetching menu data from the backend API occurs asynchronously without blocking the UI thread.

   * **viewModelScope and Dispatchers.IO:**  
     The `viewModelScope` manages the coroutine lifecycle, and `Dispatchers.IO` ensures that the network operation runs on a thread optimized for I/O tasks.

   * **Error Handling in Background:**  
     If the API call fails, the coroutine updates the `LiveData` with an empty list, preventing UI crashes and allowing graceful error handling.

|![image](https://github.com/user-attachments/assets/7f1932ef-4cb6-4e0d-8875-f99ffa398cb1)|
|-----------|
|This code snippet shows the `loadMenuItems()` function that fetches menu data from the backend API asynchronously.|

###### Main steps that explain the multithreading strategy:
1. **Launch Coroutine in viewModelScope:**  
   A coroutine is started in `viewModelScope` to fetch menu data from the backend API.

2. **Perform Network Request:**  
   The data is retrieved using Retrofit in the background thread provided by `Dispatchers.IO`.

3. **Update LiveData:**  
   The fetched menu items are stored in `MutableLiveData`, allowing automatic UI updates via observers.

---

##### **Sorting Menu Items**

The `sortMenuItemsByPrice()` function in the `RestaurantMenuViewModel` uses in-memory sorting of menu items on a background thread. While it operates on already-loaded data, it avoids blocking the main thread by leveraging coroutines for computational efficiency.

   * **CoroutineScope:**  
     Sorting operations are performed asynchronously within the coroutine to maintain UI responsiveness during sorting.

   * **LiveData Updates:**  
     Once the sorting is complete, the `MutableLiveData` is updated, triggering UI changes without manual intervention.

|![image](https://github.com/user-attachments/assets/94ca9e99-b574-49ca-af70-405b73fb1587)|
|-----------|
|This code snippet demonstrates the `sortMenuItemsByPrice()` function that sorts menu data asynchronously.|

###### Main steps that explain the multithreading strategy:
1. **Launch Coroutine:**  
   Sorting operations are performed asynchronously to avoid blocking UI interactions.

2. **Update Data:**  
   The sorted menu list is assigned to `MutableLiveData`, ensuring that the UI reflects the changes immediately.

## f. Specify what is your caching strategy(ies). only suggested on one platform. (Flutter) 

For the feature of discounts in restaurants. We implemented a Network first,fallback on cache strategy.

Strategy Flow

* Network Request: An HTTP request is attempted to the API to obtain the restaurants with a specific type of discount.
* If the Request is Successful: The data received from the API is stored in the cache (Shared Preferences) to be reused in the future.
* If the Request Fails: It checks if there is cached data. If there is not, an error message is displayed and the user is allowed to try again.

![image](https://github.com/user-attachments/assets/053ddd2e-7559-4b0e-9815-06bc2cbf4609)



## Ethic video

https://youtu.be/S6B1vPd28vw

## BONUS 

good group habits

https://youtu.be/FPB2avrdoCs