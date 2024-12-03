# [Max 15 points] Design solutions with eventual connectivity strategies and argue your  choices.  You must describe  which  eventual  connectivity  scenarios  are  you going  to  manage.  Moreover,  you  should  describe  your  eventual  connectivity scenarios and show how the app behaves on them

## Scenario #1 No Internet while trying to access nearby restaurants feature(Santiago Rodriguez Cruz)

Scenario: The user attempts to  see the nearby restaurants without an internet connection

Description: User opens the "restaurants nearby" screen while his device is offline

Strategy
To handle this scenario, we are using an online-first strategy with offline fallback, with a local cache mechanism. The strategy is divided into the following steps:

Check Connectivity and Load Data:

When opening the screen, the app attempts to get the latest restaurant data from the server.
If there is no connection, the app loads the restaurant data from the local cache file.

Check Data in Cache:

If the cache contains data (i.e. if the user had previously loaded the data while online), the app displays that data on the screen.
If the cache is empty (because the user had never opened the screen while online), the app displays an error message notifying that there is no connection and redirects the user back to the restaurant list.

![image](https://github.com/user-attachments/assets/3e826caa-ed96-47df-96ba-e7c1865cd6a6)

Code Snippets:

![image](https://github.com/user-attachments/assets/9dc1b703-57f2-4cbc-b05b-43986b8b9511)

This is  the main part where we check for the EC scenario. We first do the online approach,then we fallback to the cache and finally we show the user error

![image](https://github.com/user-attachments/assets/86a5ffe8-5dbb-4197-bf39-651c0a70081a)

This is the structure of the alert itself, on OK the user is redirected to the restaurant list page

## Scenario #2: The user attempts to mark as visited a restaurant but its device is not connected to internet (Juan David Martínez)

This scenario occurs when an user tries to mark the restaurant as visited but the device is not connected to internet.
In this case, we pop up a notification to the user indicating that the request could not be done due to lack of internet connection

![image](https://github.com/user-attachments/assets/79d2d384-3030-455f-83fe-18a80992cca9)

We check this by a function that tells us if there is connection or not.

![image](https://github.com/user-attachments/assets/024d50ea-4956-4971-8992-b0dbab6fa53c)

Finally, once the application is reconnected to internet the request is sent and is marked as visited

## Scenario #3: The user attempts to mark as visited a restaurant but the server is not working
This scenario occurs when an user tries to mark the restaurant but the server is not working.
In this case, we pop up a notification to the user indicating that the request could not be done because the server is not working.

![image](https://github.com/user-attachments/assets/f8052228-b5e8-4905-8d46-0997851a016c)

We do this confirmation by the response code that the request can give us. If it is not 200, so the server is not working.

![image](https://github.com/user-attachments/assets/aa3a5725-e971-4e3c-a0e6-ea88b923d3c0)

In this case, once the server is up again the request will be because the request has been sent and it needs to be executed again.

## Scenario #4 : Login without internet connection (Sebastián Murcia)

![login](https://github.com/user-attachments/assets/d54affa7-e6dd-4fdf-a788-e031a05fc991)

The provided code snippet is a `LoginViewModel` class in Flutter that handles user authentication. It includes connectivity checks to ensure the device is online before attempting to authenticate the user. Here’s a detailed explanation of the connectivity scenario:

1. **Connectivity Check**:
   - The `login` method first checks the device's internet connectivity using the `Connectivity` package.
   - `Connectivity().checkConnectivity()` is called to determine the current connectivity status.
   - If there is no internet connection (`ConnectivityResult.none`), the method stops further execution, updates the loading state, and shows an error dialog indicating "No internet connection!".

2. **Input Validation**:
   - The method checks if the email or password fields are empty.
   - If either field is empty, it stops further execution, updates the loading state, and shows an error dialog indicating "Empty fields are not valid!".

3. **Authentication Process**:
   - If the device is connected to the internet and the input fields are valid, the method attempts to authenticate the user by calling `userService.authenticate(email, password)`.
   - This call is wrapped in a `try-catch` block to handle potential exceptions, including a `TimeoutException` if the request takes longer than 4 seconds.

4. **Handling Authentication Results**:
   - If authentication is successful (`isAuthenticated == true`), the method clears the input fields and navigates to the `RestaurantsListPage`.
   - If authentication fails, it shows an error dialog indicating "Wrong Email/Password!".

5. **Error Handling**:
   - If a `TimeoutException` occurs, it shows an error dialog indicating "Request timed out. Please try again.".
   - For any other exceptions, it shows an error dialog indicating "Server Error. Retry!".

6. **Error Dialog**:
   - The `_showErrorDialog` method is used to display error messages in a dialog box with a consistent style.

The code ensures that the user is informed about connectivity issues and input validation errors before attempting to authenticate. It provides a robust mechanism to handle different scenarios, including no internet connection, empty input fields, authentication failures, and server errors, enhancing the overall user experience.

![loginError](https://github.com/user-attachments/assets/bdc87727-68d7-4ba3-8368-100fbd6af9ca)


## Scenario #5 : Register without internet connection (Sebastián Murcia)

![register](https://github.com/user-attachments/assets/50852745-aa58-4506-bfa7-c4cb86b5404b)

The provided code snippet is a `RegisterViewModel` class in Flutter that handles user registration. It includes checks to ensure the validity of the email and the presence of all required fields before attempting to register the user. Here’s a detailed explanation of the connectivity scenario:

1. **Email Validation**:
   - The `register` method first checks if the provided email is valid using the `isValidEmail` method.
   - If the email is not valid, it stops further execution and shows an error dialog indicating "Please enter a valid email."

2. **Field Validation**:
   - The method checks if any of the required fields (first name, last name, email, password) are empty.
   - If any field is empty, it stops further execution and shows an error dialog indicating "All fields are required."

3. **Registration Process**:
   - If all fields are valid, the method sets `isLoading` to `true` and attempts to register the user by calling `userService.register(firstName, lastName, email, password)`.
   - This call is wrapped in a `try-catch` block to handle potential exceptions, including a `TimeoutException` if the request takes longer than 2 seconds.

4. **Handling Registration Results**:
   - If registration is successful (`isRegistered == true`), the method navigates to the `RestaurantsListPage`.
   - If registration fails, it shows an error dialog indicating "Failed! Try another email."

5. **Error Handling**:
   - If a `TimeoutException` occurs, it shows an error dialog indicating "Server timeout!"
   - For any other exceptions, it shows an error dialog indicating "An error occurred!"
   - When there is no connection the message “An error ocurred!” is displayed.

6. **Error Dialog**:
   - The `_showErrorDialog` method is used to display error messages in a dialog box with a consistent style.

The code ensures that the user is informed about email validity and required field errors before attempting to register. It provides a robust mechanism to handle different scenarios, including invalid email, missing fields, registration failures, and server errors, enhancing the overall user experience.
   
![registerError](https://github.com/user-attachments/assets/13dbcfaf-0e02-4dbc-8873-5eeeac7e49f5)


## Scenario #6 : Restaurant List without internet connection (Sebastián Murcia)

![restaurants](https://github.com/user-attachments/assets/f160b694-3835-441f-b7c5-25fb2a70fa8f)

The provided code snippet is a `RestaurantsListViewModel` class in Flutter that manages the list of restaurants and handles connectivity checks. Here’s a detailed explanation of the connectivity scenario:

1. **Initial Connectivity Check**:
   - The constructor calls `_checkConnectivity` to determine the initial connectivity status.
   - It also listens for connectivity changes using `Connectivity().onConnectivityChanged` and fetches the restaurant list if the device is connected.

2. **Connectivity Check Method**:
   - The `_checkConnectivity` method checks the current connectivity status using `Connectivity().checkConnectivity()`.
   - It updates the `_isConnected` state and notifies listeners if there is a change.

3. **Fetching Restaurants**:
   - The `fetchRestaurants` method first checks connectivity by calling `_checkConnectivity`.
   - If there is no internet connection, it sets an error message and stops further execution.
   - If connected, it sets `_isLoading` to `true` and attempts to fetch the restaurant data from the API.
   - The API call is wrapped in a `try-catch` block to handle potential exceptions, including a timeout if the request takes longer than 4 seconds.
   - On success, it updates the restaurant lists and clears any error messages.
   - On failure, it sets an error message and updates the connectivity status.

4. **Fetching Recommended Restaurants**:
   - Similar to `fetchRestaurants`, but it fetches recommended restaurants for a specific user ID.
   - It follows the same connectivity checks and error handling procedures.

5. **Filtering Restaurants**:
   - The `filterRestaurants` method filters the restaurant list based on a search query.
   - The `filterRestaurantsByCuisine` method filters the restaurant list based on a specific cuisine type.
   - Both methods update the `_filteredRestaurants` list and notify listeners.

6. **Getting Cuisine Types**:
   - The `getCuisineTypes` method returns a set of unique cuisine types from the restaurant list.

The code ensures that the restaurant data is only fetched when there is an internet connection. It handles connectivity changes dynamically and provides robust error handling for various scenarios, including no internet connection and API request failures. This enhances the user experience by providing timely feedback and maintaining the app's functionality even in the absence of connectivity.

![restaurantError](https://github.com/user-attachments/assets/b455f0dc-ebda-47e8-97af-d4cabc8c6cd1)


# Sprint 4 Strategies

Discounts on Restaurants:ECns are handled either with cache or in lack of both cache and internet a message error is displayed and the user is redirected to a view without ECn risk.

Menu Details: ECns are handled with cache and feature regaining on reconnection:If there's no cache and no internet, a warning is displayed and the app will automatically update with recent data when connection is restored.ECn propagation handled by blocking interaction with restaurant cards to restaurant detail

Likes/Dislike on menu items:Network only approach. Displays warning and functionality is blocked until internet is back.


