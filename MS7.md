## Features to implement in sprint 2

| **Functionality**                | **Description**                                               | **Category**                                   | **Business Questions (Solved)**                                                                                                      |
|----------------------------------|---------------------------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Nearby Restaurants               | Shows nearby restaurants using the phone's GPS                | Phone sensor, External service, Context-aware  | Type 1: What is the average loading time for the "Nearby Restaurants" feature? <br>Type 3: How often do users access the "Nearby Restaurants" feature? |
| History                          | Allows the user to see the history of visited restaurants      | Answers Type 2 questions                       | Type 2: How often does the user visit the same restaurant within a week? |
| Personalized Recommendations     | Suggests restaurants based on visit history                   | Smart feature                                  | Type 2: What characteristics do the most frequently chosen restaurants have? |
| User Authentication              | Registration and login via Auth0                              | Authentication                                | N/A |



## [Max 5 points] At this point you have identified basic value proposition of your solution. Now, you have to complement it taking into account the following questions, How do the smart features help me to generate value?, How do the CAS features help me to generate value?

### Smart Feature: Personalized Recommendations

#### How it Generates Value
The **Personalized Recommendations** feature enhances user experience by analyzing dining history and preferences to suggest relevant restaurant options. This tailored approach reduces decision fatigue, increases engagement, and improves satisfaction, as users receive more appropriate and timely suggestions. By offering recommendations that fit user profiles, the app encourages repeated use, creating higher retention rates and user loyalty.

### Context-Aware System (CAS) Feature: Nearby Restaurants

#### How it Generates Value
The **Nearby Restaurants** feature utilizes GPS data to provide real-time, location-based restaurant suggestions. This saves users time by instantly showing dining options near them. By leveraging the user's context (location), the app becomes a convenient tool for daily use, improving usability and making the app an indispensable part of the user’s dining decisions. This feature fosters frequent interactions, leading to higher engagement and ongoing value creation.

## [Max 20 points] At this point you have defined all the important aspects of UI/UX (e.g., (i) colour palette and its rationale; (ii) Fonts; (iii) icons; (iv) images and illustrations(v) UI prototype; (vi) navigational patterns.). Now you must apply these aspects and concepts to your prototype. You mustdesign and show us these aspects in 2*6 views (mockups). 12 is the number of members of your

### 1. Color Palette:
* Primary Color (Red): The bright red used across the login page and throughout the app establishes a bold and energetic feel. Red typically conveys passion and excitement, which can be great for a food-related app where excitement around dining and discovering new restaurants is key.

* Contrasting Colors (White & Black): The background behind the form fields is white, providing a clean, minimalist look that ensures legibility. Black is used for text to create strong contrast, enhancing readability against the white background.

* Accent Colors (Yellow & Gray): These could be further integrated for calls-to-action (like buttons) or for visual emphasis.

![Captura](https://github.com/user-attachments/assets/6334d50b-95a3-426b-a474-970b814b330d)

### 2. Icons and Images:
* **Icons**:
The use of icons (like the location pin and the profile icon) is consistent with modern mobile design patterns. These icons are simple, intuitive, and self-explanatory, which enhances usability.

| Logo | Location | Filter |
|------|----------|--------|
| ![logo](https://github.com/user-attachments/assets/f99173d6-2e27-42a5-b35b-17be422b8f8e) | ![location](https://github.com/user-attachments/assets/1e869113-edef-42e3-82f4-5a68571cdcbc) | ![filter](https://github.com/user-attachments/assets/6124a62c-6a2f-49c5-9209-eda0d0df0fba) |

### Navigational Patterns:
* Top **Navigation Bar**:
The back button on the restaurant details page allows users to easily return to the previous screen, following a familiar mobile navigation pattern.
The nearby restaurants button at the top allows users to explore their options based on location, a key function for restaurant apps.
* **Scrolling Patterns:**
On the listing page, users can scroll through a vertical list of restaurants, which is a natural and expected pattern for users exploring options. The detail page likely supports vertical scrolling as well, allowing users to see more details about the restaurant, its menu, and location without leaving the screen.


### Figma views (12)

These are the main views of GastroAndes app, here we list at least the 12 views with navigability

[Figma views](https://www.figma.com/design/klxcHfKc0zC6irnSndPIWG/MS2-Prototype?node-id=0-1&t=yNUUbPb0uyI7shC6-1)

https://www.figma.com/design/klxcHfKc0zC6irnSndPIWG/MS2-Prototype?node-id=0-1&node-type=canvas&t=HB1GEosNeyyfpIB5-0

new link: https://www.figma.com/design/klxcHfKc0zC6irnSndPIWG/MS2-Prototype?node-id=0-1&node-type=canvas&t=HB1GEosNeyyfpIB5-0

### Kotlin views

In order to advance in Sprint 2 we defined some views (can see it in the issues of the kotlin project)

[Kotlin repository](https://github.com/G25-Constr-Aplic-Moviles/kotlin-app)