This page is created to document the requirements for the term project.

## Functional Requirements

1. Food providers as well as others users should be able to provide recipes.

2. Application should be able to compute macro and micro nutrients of recipes based on ingredients.

3. Turkish translations of the descriptions and ingredients should be supplemented.

4. Application should provide user a private space where they can save items of interest.

5. The items in users private space can be ingredients, ready food, and recipes.

6. Users should be able to specify their food preferences, such as allergies, dietary restrictions, likes,
dislikes.

7. Users of this system should be able to provide food centric responses to content.

8. Users should be able to follow other users activities.

9. Users should be able to communicate about food.

10. The system should recommend ingredients, recipes, and locations to eat to users based on their food preferences and food social network.

11. Food providers should be able to publish daily and monthly menus linked to the nutritional information.

12. The system should provide food providers with reports that provide user feedback associated with the food they
provide.

13. API service should be created to handle requests.

14. Bogazici University Cafeteria should be used as pilot case.

15. The subscription and notification should be handled using W3C Activity Streams 2.0.

16. Warnings should be provided when in query results for users who have restrictions to assist them.

17. Users should be able to track their nutritional by providing a list of what they have eaten.

18. Users should also be provided with recommendations based on their preferences and restrictions.

19. Users should be able to browse, search, advanced search ingredients and recipes.

20. Users can create their own profile and fill their personal information.

21. Users may tag posts using wikiData.

21. Users can define their daily calorie and nutrient needs with min and max limits.

22. Users can get food recommendation based on their daily calorie and nutrient intake levels.

23. Recommended meals can be categorized like breakfast, lunch, dinner etc.

24. Users are able to create new recipes from existing recipes by revising option.

25. Users are able to edit and delete recipes.

26. Users are able to create new ingredients with their and nutrient levels.

27. Food providers can create their company page.

28. Search function can show the food user searched for as well as the restaurants that provide the searched food.

29. Users are able to see recipe details (steps to make it, title, description, time to make it)

30. Search function has filtering and sorting capability based on ingredients, calorie levels, food providers etc.

31. Users are able to set their privacy level. For example, who can see what they eat or not.

32. Users are able to delete their accounts but still hold the recipes they created in the database.

33. Users are able to download the recipe as pdf.

34. Users are able to search for other users or food providers.

35. Users should have a dashboard where they can see their daily, weekly activities in terms of nutrients they take.

## Non-Functional Requirements

1. The system shall be up 99% of the time.

2. The landing page's response time should be under 5 seconds.

3. API calls should response under 5 seconds.

4. The overall system should be backed up every day.

5. Required input fields should have validation.

6. The communication between the server and the client should be encrypted over HTTPS.

7. The system should be resilient against DDOS attacks.

8. Passwords must use at least three of the four available character types: lowercase letters, uppercase letters, numbers, and symbols.

9. Passwords can’t contain the user name or parts of the user’s full name, such as their first name.

10. Data should be protected from unauthorized access.

11. The system should handle at most 100 request/second.

12. The system language should be English.

13. The system should support these browsers: Google Chrome, Firefox, Safari (latest available versions)