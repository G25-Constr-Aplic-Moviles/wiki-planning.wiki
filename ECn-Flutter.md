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

## Scenario #2: The user attempts to mark as visited a restaurant but its dispositive is not connected to internet

![image](https://github.com/user-attachments/assets/79d2d384-3030-455f-83fe-18a80992cca9)



## Scenario #3: The user attempts to mark as visited a restaurant but the server is not working

![image](https://github.com/user-attachments/assets/f8052228-b5e8-4905-8d46-0997851a016c)


