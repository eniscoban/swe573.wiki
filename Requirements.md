# We Are What We Eat
## Purpose
The purpose of this document is to build an nutritional assistant in which users can share and reach information about recipes.
## Intended Audience
This project is a prototype for a social recipe sharing network and has been implemented under the guidance of college professors. This project aims to be useful for the people who care what they eat and food providers who care what they serve.
## Project Scope
The purpose of this community tool is to increase awareness about healthy nutrition, gather people who has common interests and concerns, create a reachable database for healthy food and become a promotion center for food providers by providing them a platform which menus can be shared. 

## Product Perspective
* **User**: All members are defined as user. It includes name, email address, password, gender, age and a limited text description data.
* **Food Provider**: It is a feature that any user can use/activate. Users who want to provide food can create a provider page. Food Providers can create menu and release an address which users can reach and consume specified menu. 
* **Recipe**: It includes a name and ingredients and nutritional values. It can be published by any user.
* **Menu**: It includes one or many recipes. It can be published by only food providers.
* **Tag**: It includes just a name. It may be added to recipes and menus. e.g.: "#BetterAfterGYM", "#glutenFree", "#VeganFriendly"

## Functional Requirements:
### System Functions
1. System shall be able to allow new users to signup and existing users to login.
2. System shall be able to provide a personal profile page (url) to users.
3. System shall provide a personal feed page (as home) that composed of followed user's recipes and food provider's menus to its users.
4. System shall be able to provide a detailed search page to find recipes, menus, food providers and users.
5. System shall be able to provide a notification page to inform user when any comment added, liked or followed by another user.
6. System may provide a map page to show nearby food providers.???
7. System shall have a recommendation system for users to discover new recipes and menus.
8. System shall be able to alert user when any allergie or restriction detected.
9. System shall be able to allow defining different user privileges such as admin and editor.
10. System shall be able to let admin to punish/block users, delete irrelevant content, add/edit/delete nutritional values, translations.
11. System shall be able to let editors to add/edit/delete nutritional values, translations.
12. System shall be able to provide an public API about nutritional values which response a JSON output. Output must respect W3C Activity Streams 2.0 standards.

### User Functions
13. Users shall be able to publish their own recipes.
14. Users shall be able to add tags to their recipes while publishing.
15. Users shall be able to add photos to their recipes.???
16. Users shall be able to create new food provider page.
17. Users shall be able to follow both other users and food provider pages.
18. Users shall be able rate food provider pages with 0/5 stars.
19. Users shall be able to like recipes and menus.
20. Users shall be able to comment recipes and menus.
21. Users shall be able to add review to food provider profiles.
22. Users shall be able define food preferences such as allergies, dietary restrictions.


### Food Provider Functions
23. Food providers shall be able to create recipes and add them to menus.
24. Food providers shall be able to add photos to their recipes.???
25. Food providers shall be able to add tags to their recipes and menus.
26. Food providers shall have a calendar to show their menus.???
27. Food providers shall be able to add menus to their calendars.
28. Food providers shall be able to add gps location data and contact information to their pages.

## Non-Functional Requirements
29. System shall be opensource to anyone.
30. System shall have a user-friendly interface.
31. System shall have a back-up system for data which collected.
32. System should have a architecture which allows to scale when user number increases. 
33. System shall be secure about user information data. Data must be encrypted and transferred via HTTPS.
34. System shall let users to delete their recipes and profiles permanently.
35. System shall be able to provide both English and Turkish language support.