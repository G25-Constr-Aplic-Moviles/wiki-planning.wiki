# [Max 15 points] Design solutions with eventual connectivity strategies and argue your  choices.  You must describe  which  eventual  connectivity  scenarios  are  you going  to  manage.  Moreover,  you  should  describe  your  eventual  connectivity scenarios and show how the app behaves on them

## Scenario #1 No Internet During Login Attempt (Juan David Orduz)

Scenario:
The user attempts to log in without an internet connection.

Strategy:
To ensure a smooth experience, the app implements several checks before initiating the login process:

  * 1 Validation of Email and Password: The app requires that both the email and password fields are filled out correctly. If either field is empty, the user receives a prompt to fill in both fields. Additionally, the email format is validated to ensure it’s a valid address.

   * 2 Internet Connectivity Check: After confirming the fields are complete and valid, the app checks for internet connectivity. This step prevents unnecessary login attempts when the device is offline.

   * 3 User Notification: If no connection is detected at this stage, the app shows a specific message: “No hay conexión a Internet. Intenta más tarde.” This message is clear and helps users understand that the login failure is due to connectivity issues rather than incorrect credentials.

This approach reduces user frustration by addressing common connectivity issues in advance and preventing generic error messages when there’s no connection.

Here are the key code snippets that make this functionality work :

![image](https://github.com/user-attachments/assets/79eaac73-0fe8-4b00-b163-44c75693e249)

The isNetworkAvailable() function checks network connectivity, and the Toast message communicates the connectivity issue to the user
