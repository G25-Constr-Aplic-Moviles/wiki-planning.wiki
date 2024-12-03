For the flutter app we used the dart devtools profiler to search for any micro optimizations we could do to improve the application. Fortunately, we found no performances errors, redundant calling network requests, memory leakage nor CPU over usage.

For example, related to the GPU rendering for the main home page (which is the main page where all the things are loaded) both UI and Raster thread executed efficiently for the page rendering.

![WhatsApp Image 2024-12-02 at 11 28 28 PM](https://github.com/user-attachments/assets/6680f838-9d49-482c-ad54-68a031adf500)

Also, the memory usage during the calling of the main principal events in the app as fetching restaurants, fetching the restaurant details and fetching the menu item details was really simple and as you can see the in following image the memory management was efficiently. 

![WhatsApp Image 2024-12-02 at 11 29 36 PM](https://github.com/user-attachments/assets/ec6270d5-0ea8-4c2a-99fd-3afabcd9ce71)

And just in case we tried a scenario were we thought we could find some CPU over usage as this functionality has a critical state because it uses constantly future methods to check connectivity to throw http post requests when the connection is recovered. This scenario is when you mark "Marcar visita" without internet connection the mark is saved until the device gain connection and save the mark for the history of restaurants visited.

![image](https://github.com/user-attachments/assets/c75ccceb-e8d9-46ec-a5d8-dc4703d189f9)

![WhatsApp Image 2024-12-02 at 11 30 17 PM](https://github.com/user-attachments/assets/62a48d97-e54a-4b84-957f-49f56ec06af6)

This image shows the time that each method takes time of the CPU and as you can see the methods takes the same amount of time approximately so no method is taking too long the CPU usage.




