# [Max 15 points] Design solutions with eventual connectivity strategies and argue your  choices.  You must describe  which  eventual  connectivity  scenarios  are  you going  to  manage.  Moreover,  you  should  describe  your  eventual  connectivity scenarios and show how the app behaves on them

## Scenario #1 No Internet During Login Attempt Generic Message (GM)  (Juan David Orduz)

Scenario:
The user attempts to log in without an internet connection.

Strategy:
To ensure a smooth experience, the app implements several checks before initiating the login process:

  * 1. Validation of Email and Password: The app requires that both the email and password fields are filled out correctly. If either field is empty, the user receives a prompt to fill in both fields. Additionally, the email format is validated to ensure it’s a valid address.

   * 2. Internet Connectivity Check: After confirming the fields are complete and valid, the app checks for internet connectivity. This step prevents unnecessary login attempts when the device is offline.

   * 3. User Notification: If no connection is detected at this stage, the app shows a specific message: “No hay conexión a Internet. Intenta más tarde.” This message is clear and helps users understand that the login failure is due to connectivity issues rather than incorrect credentials.

This approach reduces user frustration by addressing common connectivity issues in advance and preventing generic error messages when there’s no connection.

![Imagen de WhatsApp 2024-11-04 a las 10 52 44_6b39d3bd](https://github.com/user-attachments/assets/9752cb52-8024-43c0-b32a-4bff8f17475b)


Here are the key code snippets that make this functionality work :

![image](https://github.com/user-attachments/assets/79eaac73-0fe8-4b00-b163-44c75693e249)

The isNetworkAvailable() function checks network connectivity, and the Toast message communicates the connectivity issue to the user

To resolve the issue of a Generic Message (GM) in the app, the error handling is designed to provide specific, actionable feedback to users when connectivity issues occur. Instead of a single, ambiguous error, the app distinguishes between different error types, such as no internet connection, server unavailability, or slow network. For instance, if there’s no connection, the app displays, “No hay conexión a Internet. Intenta más tarde,” which clearly explains the issue, offers a solution, and suggests next steps.

## Scenario #2 No Internet During Review Submission Generic Message  (Juan David Orduz)
Scenario:
The user attempts to submit a restaurant review without an internet connection.

Strategy:
To provide a seamless user experience, the app performs a series of checks before initiating the review submission:

  * 1. Input Validation: The app verifies that the review text is not empty and that a star rating has been selected. If the review text is blank, the app prompts the user to enter content. Similarly, if no rating has been chosen, a message asks the user to select a rating.

  * 2. Internet Connectivity Check: After confirming the input fields are valid, the app checks for network availability to avoid sending data when the device is offline.

  * 3. User Notification: If no internet connection is detected, the app displays a specific message: “No hay conexión a Internet. Intenta más tarde.” This provides clear feedback, helping users understand that the submission failed due to connectivity issues, not due to any input problem.

![image](https://github.com/user-attachments/assets/576ef146-26b2-43ee-952c-4c0a4f5ea22f)

Code Explanation:
The core of this functionality is implemented through a connectivity check function isNetworkAvailable() and a series of validation steps within the addReview() method.

![image](https://github.com/user-attachments/assets/329b3472-3db9-4c8d-82c2-c50d499d5ab7)

This approach helps reduce user frustration by providing immediate and specific feedback for connectivity issues, distinguishing between user input errors and network problems.

## Scenario #3 Viewing History of Visited Restaurants No Internet During Load Attempt (Juan David Orduz)
Scenario: The user tries to view the history of visited restaurants while the device is not connected to the internet.

Strategy: To maintain an intuitive user experience and avoid confusion when data retrieval is attempted without an active connection, the following approach is implemented:

   * 1. Internet Connectivity Check: Before fetching the user's history, the app runs a check to verify network availability. This prevents the history screen from attempting to load data and displaying an empty or error-prone list.

   * 2. User Notification: If no network is detected, the app immediately informs the user with a clear, specific message: “No hay conexión a Internet. Intenta más tarde.” This proactive notification reassures the user that the problem lies with connectivity and not with the app's performance.

   * 3. Streamlined Experience: By implementing this early check, the app ensures that the user does not experience frustration from a blank or laggy screen due to failed data fetching attempts.

![image](https://github.com/user-attachments/assets/e3d1ee04-2e84-45de-80a0-d5f326e65767)

The following code section from HistoryActivity.kt showcases how network availability is checked, and the user is informed of connectivity issues:

![image](https://github.com/user-attachments/assets/b59dd169-7d36-406a-ac1f-0b46dbaa2752)

## Scenario #4 No Internet During Attempt to Load Reviews for a Restaurant (Juan David Orduz)
Scenario: The user attempts to view the list of reviews for a restaurant when their device is not connected to the internet. (Juan David Orduz)

Strategy: To ensure a smooth experience and reduce user confusion when attempting to access restaurant reviews offline, the app takes a comprehensive approach to handle connectivity issues:

   * 1. Internet Connectivity Check: Before making any network requests to fetch restaurant reviews, the app verifies whether the device has an active internet connection. This preemptive step helps prevent unnecessary attempts to load data when offline.

   * 2. User Notification: If no internet connection is detected, the app displays a clear and specific message: “No hay conexión a Internet. Intenta más tarde.” This feedback ensures the user understands that the issue is due to connectivity and not a problem with the app or its data.

   * 3. Error Prevention: By halting the process early if there is no connection, the app avoids displaying incomplete or empty review sections, enhancing the user experience and preventing confusion.

![image](https://github.com/user-attachments/assets/2b707ec5-ad0f-4f67-89e2-359b0d44d3a3)

The following snippet from ReviewActivity.kt demonstrates how network availability is checked before attempting to load reviews:

![image](https://github.com/user-attachments/assets/2c769f34-29ee-4329-ad5c-7a4f8502a6bd)


## Scenario #5 No Internet During Attempt to Access Nearby Restaurants Feature  (Santiago Antolinez)
Scenario: The user attempts to acces the nearby restaurants feature when their device is not connected to the internet.

Strategy: To ensure a smooth experience and reduce user confusion when attempting to access the nearby restaurants feature offline, the app takes a comprehensive approach to handle connectivity issues:

   * 1. Internet Connectivity Check: Before making any network requests to fetch the nearby restaurants view, the app verifies whether the device has an active internet connection. This preemptive step helps prevent unnecessary attempts to load data when offline.

   * 2. User Notification: If no internet connection is detected, the app displays a clear and specific message: “Por favor, verifica tu conexión a Internet e inténtalo nuevamente más tarde” This feedback ensures the user understands that the issue is due to connectivity and not a problem with the app or its data.

   * 3. Error Prevention: By halting the process early if there is no connection, the app avoids crashing or displaying an incomplete or empty map, enhancing the user experience and preventing confusion.

![image](https://github.com/user-attachments/assets/75d5f8a1-6def-4792-878f-12ddc03eae0f)

The following snippet from RestaurantListActivity.kt demonstrates how network availability is checked before attempting to load the view:

![image](https://github.com/user-attachments/assets/fdcd74bc-591b-4529-a62c-0090f78f7750)

## Scenario #6 No Internet During Attempt to Access to a Restaurant´s Detail  (Santiago Antolinez)
Scenario: The user attempts to acces to a restaurant´s detail when their device is not connected to the internet.

Strategy: To ensure a smooth experience and reduce user confusion when attempting to access to a restaurant´s detail being offline, the app takes a comprehensive approach to handle connectivity issues:

   * 1. Internet Connectivity Check: Before making any network requests to fetch a restaurant´s detail view, the app verifies whether the device has an active internet connection. This preemptive step helps prevent unnecessary attempts to load data when offline.

   * 2. User Notification: If no internet connection is detected, the app displays a clear and specific message: “Por favor, verifica tu conexión a Internet e inténtalo nuevamente más tarde” This feedback ensures the user understands that the issue is due to connectivity and not a problem with the app or its data.

   * 3. Error Prevention: By halting the process early if there is no connection, the app avoids displaying incomplete or empty restaurant´s information, enhancing the user experience and preventing confusion.

![image](https://github.com/user-attachments/assets/7f788cad-4cc5-4ac7-b1c8-f6016f171701)

The following snippet from RestaurantAdapter.kt demonstrates how network availability is checked before attempting to load the view:

![image](https://github.com/user-attachments/assets/2127d306-7e08-46f3-bdd4-c3240889b27c)

## Scenario #7 No Internet During Register Attempt Generic Message (GM)  (Santiago Antolinez)

Scenario:
The user attempts to register without an internet connection.

Strategy:
To ensure a smooth experience, the app implements several checks before initiating the register process:

  * 1. Validation of Names, Email and Password: The app requires that both names (first name and last name), the email and the password fields are filled out correctly. If any of those fields is empty or doesn´t follow valid standards the user receives a prompt to fill missing fields or correct the incorrect ones.

   * 2. Internet Connectivity Check: After confirming the fields are complete and valid, the app checks for internet connectivity. This step prevents unnecessary register attempts when the device is offline.

   * 3. User Notification: If no connection is detected at this stage, the app shows a specific message: “Por favor, verifica tu conexión a Internet e inténtalo nuevamente más tarde” This message is clear and helps users understand that the register failure is due to connectivity issues rather than incorrect credentials.

This approach reduces user frustration by addressing common connectivity issues in advance and preventing generic error messages when there’s no connection.

![image](https://github.com/user-attachments/assets/e536f4e8-0bdf-477c-8d90-67ff099833a3)

Here are the key code snippets that make this functionality work :

![image](https://github.com/user-attachments/assets/117bee8c-0915-41ac-9126-19acb28dbf98)

To address the issue of a Generic Message (GM) in the app's registration feature, error handling is configured to provide specific, actionable feedback to users during connectivity issues. Instead of displaying a single, vague error message, the app identifies various error types, such as no internet connection, server unavailability, or slow network. For example, if there’s no connection, the app shows “Por favor, verifica tu conexión a Internet e inténtalo nuevamente más tarde”, clearly explaining the issue, offering guidance, and suggesting next steps for users attempting to register.

## Scenario #8 Restaurant detail

Scenario:
The user attempts to enter a detail of a item in a restaurant

Strategy:
To ensure a smooth experience, the app implements the usage of local memory to semi persist the info of each detail

![Imagen de WhatsApp 2024-12-02 a las 16 13 57_f815b3eb](https://github.com/user-attachments/assets/523dc013-a404-4218-a404-1db25d2ee2a7)

![image](https://github.com/user-attachments/assets/e536f4e8-0bdf-477c-8d90-67ff099833a3)

as it can be seen in the image even if theres not internet connection the detail of a menu item shows. this helps the user to keep searching something to eat even if theres not connection.

![Imagen de WhatsApp 2024-12-02 a las 16 13 57_e161c169](https://github.com/user-attachments/assets/4cf9c51b-352d-45dd-8e23-0f37ba4eac84)

On the other side any other think like access to other features display a message that do not allow the user to enter

Here are the key code snippets that make this functionality work :

![image](https://github.com/user-attachments/assets/2ffd2978-3ee6-4dc1-b994-7405468f000c)

what we are doing here is to add the info of the Item in the shared preferences. this allows the info to be saved

![image](https://github.com/user-attachments/assets/6074a2f3-0756-4307-af66-d3e51de6da85)

On the activity of the menu item we get the dish info if theres not connection as it was seen above. all together makes the life of the user easy as he can keep using features event if there is not internet

