At this point we defined different scenarios to analyze the app performance.

To comprehend this, we need to establish a format to understand how to make a correct interpretation of the data:

In GPU rendering we have horizontal bars with different colors, to understand what do they mean we have the following data:

* Green (16ms frame - 60 FPS): Indicates optimal performance. Frames in this range maintain smooth animations and interactions.

* Yellow (21ms frame - 47 FPS): Represents a slight performance drop. The application is struggling to render frames consistently, which may result in noticeable stutter.

* Red (31ms frame - 32 FPS): Indicates poor performance. Frames take too long to render, resulting in significant lag or choppiness in the user experience.

On the other hand, overdrawing occurs when the application draws the same pixels multiple times in a single frame. This is common in layered UI designs and can negatively impact performance, especially on devices with limited GPU power.

![image](https://github.com/user-attachments/assets/0a3aec0d-0932-4f1c-b572-4f48667d3a80)

1X (Blue): Pixels drawn once – optimal.

2X (Green): Pixels drawn twice – acceptable.

3X (Light Red): Pixels drawn three times – problematic.

4X+ (Dark Red): Pixels drawn four or more times – highly problematic and should be avoided.

## Overview

here we present an analysis of the overdrawing and rendering of our main app scenarios

### Restaurant main view

Overdraw is caused by multiple overlapping elements such as banners, advertisements, pop-ups (e.g., the download dialog), and layered UI components. The red zones in overdraw indicate areas of inefficiency, where rendering is repeated unnecessarily, increasing GPU load and reducing performance. in the case of this view we can see there are good components in a mayority. this suggests the good usage of UI components over our app


![image](https://github.com/user-attachments/assets/4e5596c8-5b20-4244-95ad-185a25a3dd81)

### Restaurant detail

 Green bars indicate smooth rendering in some parts, suggesting optimal performance for static UI elements. However, there is frequent yellow (21 ms) and red (31 ms) bars point to rendering delays and significant lag, likely caused by dynamic elements like advertisements, progress indicators, or heavy webpage assets.

![image](https://github.com/user-attachments/assets/d4ef279d-4c4c-4f38-9e9c-9144db116874)

On this part we want to address one some of our biggest mistakes and in that order of ideas design multple micro optimization solutions. let see some of those scenarios: 

## 1. Use memory friendly data structures (reviews feature)
In our code we are using memory friendly data structures such as the array map, since sprint 3 to solve an ECn were we store the info of a review to have it on cache in case there is no internet we were using HashMaps that are not memory friendly. Thats why we are changing it to an arrayMaap

### Why is this a Micro-Optimization?

#### Improving Memory Efficiency:

For scenarios like the one we described above where the dataset is small the arrayMap is a better choice. It stores entries in an array rather than using a hash table, which results in lower memory consumption for small collections.

### Before

#### memory

![image](https://github.com/user-attachments/assets/f739e95c-2147-44a2-baec-160b4a90ee51)

The profiler screenshot provides insights into memory usage related to native heap allocations, particularly focusing on malloc, calloc, and realloc functions. Here's what we can infer regarding the use of HashMap:

* High Allocation Count for malloc:

  The malloc function has the highest number of allocations (4,446) and total allocation size (14,753,090 bytes). This suggests that dynamic memory allocation is frequently invoked, which is typical for data structures like HashMap that use arrays internally and resize as they grow.

* Memory Overhead:

  The Remaining Size for malloc (1,018,268 bytes) indicates memory not yet deallocated. This residual memory may correspond to objects not garbage-collected or still in use. HashMap often retains extra capacity to avoid frequent resizing, which might account for part of this memory overhead.

* Reallocations:

  The presence of realloc (369 calls, 1,051,368 bytes) indicates that memory is being resized, likely due to operations like increasing the internal capacity of a HashMap. Each time a HashMap grows, it reallocates memory to expand its internal array, which can be expensive in both time and memory.

#### CPU usage

![image](https://github.com/user-attachments/assets/7fdb6f09-ea6e-4573-9278-481a0fb7c646)

Slower Access Times (for smaller datasets):

1. When using HashMap, access times are slower. This is because HashMap requires hashing each key and dealing with potential collisions, which adds overhead. While HashMap is highly optimized for larger datasets, the complexity of hashing and collision resolution can result in higher total time and self-time metrics when working with simpler or smaller data as it is on this case. If you notice that HashMap has higher total time and self-time in your profiler, it may indicate that the overhead from hashing and handling collisions is unnecessary for the dataset size you're working with.

2. Higher Memory Overhead: HashMap has a higher memory usage compared to ArrayMap because it needs additional data structures to manage hash codes, buckets, and other metadata. For smaller datasets, this extra memory usage becomes inefficient. In contrast, ArrayMap avoids these overheads, making it more memory-efficient in scenarios with fewer entries. HashMap uses a more complex data structure, including arrays, buckets, and hash codes. This complexity leads to additional computational overhead for operations like insertion, lookup, and deletion. For smaller datasets, ArrayMap has an advantage due to its simpler implementation, which doesn’t require such complex steps.

3. Optimized for Larger Datasets: It is designed to perform well when there are many key-value pairs by leveraging its hashing mechanism and dynamic resizing capabilities. For large datasets, HashMap can reduce lookup times significantly, making it the preferred choice. However, for smaller datasets, the overhead required for hashing and resizing may not be justified. This can result in higher metrics in your profiler, such as longer execution times and larger memory allocations. For small datasets, ArrayMap tends to offer better performance due to its simpler, more efficient implementation.


### After

#### Memory

![image](https://github.com/user-attachments/assets/f3d9e823-9d96-40a0-8c79-06a4cd8af754)

![image](https://github.com/user-attachments/assets/cf91c19b-c1d0-46e8-86ad-f69e8e4debdf)

#### CPU usage 

![image](https://github.com/user-attachments/assets/27e6900d-e71f-4f85-91b3-eb3d6fa93019)

1. Faster Access Times: ArrayMap is typically more efficient in terms of both time and memory usage, especially in situations with fewer entries. It uses arrays internally, so lookups and operations on smaller datasets are faster compared to HashMap, which involves more complex hashing and collisions handling. When we see lower total time and self-time metrics, it suggests that ArrayMap is executing more efficiently because its underlying implementation is optimized for speed when there are fewer items.

2. Lower Memory Overhead: ArrayMap typically has lower memory usage than HashMap because it doesn't require hashing or storing additional information about entries (like the HashMap does with its "buckets" and "hash codes"). In the profiler, we might notice smaller memory allocations and lower memory overhead for ArrayMap when compared to HashMap, particularly if your dataset is relatively small.

3. Simpler Data Structure:ArrayMap uses a simpler data structure, typically an array of key-value pairs. This simplicity often leads to better cache locality and less overhead compared to the more complex HashMap structure, which can have internal resizing and hash collisions. If the ArrayMap usage results in fewer children calls (or lower children time) and a more straightforward self-time, this suggest that fewer auxiliary operations (like hash code calculation or collision resolution) are taking place.

4. Optimized for Small Datasets: ArrayMap is optimized for use cases where we have relatively small number of key-value pairs. Our app is operating on a small map size, ArrayMap will often perform better in terms of both speed and memory.


