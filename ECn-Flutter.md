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


