This page is created to document the requirements for the term project.

## Functional Requirements

### Application requirements

* Application should provide user a private space where they can save items of interest.

* Application should be able to compute macro and micro nutrients of recipes based on ingredients

* The system should provide food providers with reports that provide user feedback associated with the food they
provide.

* The subscription and notification should be handled using W3C Activity Streams 2.0.

* The system should recommend ingredients, recipes, and locations to eat to users based on their food preferences and food social network.

* Turkish translations of the descriptions and ingredients should be supplemented.

* API service should be created to handle requests.

* Bogazici University Cafeteria should be used as pilot case.

* Warnings should be provided when in query results for users who have restrictions to assist them.

* Search function can show the food user searched for as well as the restaurants that provide the searched food.

* Search function has filtering and sorting capability based on ingredients, calorie levels, food providers etc.

### User requirements

* Users should be able to track their nutritional by providing a list of what they have eaten.

* Users should also be provided with recommendations based on their preferences and restrictions.

* Users should be able to browse, search, advanced search ingredients and recipes.

* Users can create their own profile and fill their personal information.

* Users may tag posts using wikiData.

* Users can define their daily calorie and nutrient needs with min and max limits.

* Users can get food recommendation based on their daily calorie and nutrient intake levels.

* Recommended meals can be categorized like breakfast, lunch, dinner etc.

* Users are able to create new recipes from existing recipes by revising option.

* Users are able to edit and delete recipes.

* Users should be able to specify their food preferences, such as allergies, dietary restrictions, likes,
dislikes.

* Users of this system should be able to provide food centric responses to content.

* Users should be able to follow other users activities.

* Users should be able to communicate about food.

* Users are able to set their privacy level. For example, who can see what they eat or not.

* Users are able to delete their accounts but still hold the recipes they created in the database.


* Users are able to search for other users or food providers.

* Users should have a dashboard where they can see their daily, weekly activities in terms of nutrients they take.

* Users are able to see recipe details (steps to make it, title, description, time to make it)

* Users are able to create new ingredients with their and nutrient levels.

### Food provider requirements 

* Food providers as well as others users should be able to provide recipes.

* Food providers should be able to publish daily and monthly menus linked to the nutritional information.

* Food providers can create their company page.

### Privacy requirement

* The items in users private space can be ingredients, ready food, and recipes.

## Non-Functional Requirements

* The system shall be up 99% of the time.

* The landing page's response time should be under 5 seconds.

* API calls should response under 5 seconds.

* The overall system should be backed up every day.

* Required input fields should have validation.

* The communication between the server and the client should be encrypted over HTTPS.

* The system should be resilient against DDOS attacks.

* Passwords must use at least three of the four available character types: lowercase letters, uppercase letters, numbers, and symbols.

* Passwords can’t contain the user name or parts of the user’s full name, such as their first name.

* Data should be protected from unauthorized access.

* The system should handle 100 request/second.

* The system language should be English.

* The system should support these browsers: Google Chrome, Firefox, Safari (latest available versions)