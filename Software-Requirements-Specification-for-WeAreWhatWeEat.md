# 1. Introduction
## 1.1. Purpose
The purpose of this document is to build an nutritional assistant in which users can share and reach information about recipes.
## 1.2. Intended Audience
This project is a prototype for a social recipe sharing network and has been implemented under the guidance of college professors. This project aims to be useful for the people who care what they eat and food providers who care what they serve.
## 1.3. Project Scope
The purpose of this community tool is to increase awareness about healthy nutrition, gather people who has common interests and concerns, create a reachable database for healthy food and become a promotion center for food providers by providing them a platform which menus can be shared. 
## 1.4. Definitions and Acronyms
* **User**: All members are defined as user. It includes name, email address, password, gender, age and a limited text description data.
* **Food Provider**: It is a feature that any user can use/activate. Users who want to provide food can create a provider page. Food Providers can create menu and release an address which users can reach and consume specified menu. 
* **Recipe**: It includes a name and ingredients and nutritional values. It can be published by any user.
* **Menu**: It includes one or many recipes. It can be published by only food providers.
* **Tag**: It includes just a name and relationship with wikidata titles. Users can add tags to recipes by searching wikidata titles via wikidata API. 
* **Ingredient**: It includes any kind of foods or substances to prepare a particular dish.
* **Nutrient**: A nutrient is a substance used by an organism to survive, grow, and reproduce.
* **Nutritional value**: It refers to contents of food and the impact of constituents on body. It relates to carbohydrates, fats, proteins, minerals, additives, enzymes, vitamins, sugar intake, cholesterol, fat and salt intake. System checks nutritional values via USDA API.
* **USDA**: United States Department of Agriculture


# 2. Overall Description

## 2.1. Product Perspective
WeAreWhatWeEat is a web based application that lets users reflect their food habits and nutrition details to each other. By the help of this application users can create an archive for themselves also discover new recipes and restaurants for their taste. Furthermore, WeAreWhatWeEat aims to be an awareness tool for people who needs to know better about what they consume. 

## 2.2. Product Features
WeAreWhatWeEat is designed to increase awareness about food we consume but at the same time it kind of a social network that lets users to interact with others by commenting and liking. Herewith, users can create recipes, share them with other users, leave and get comments, follow the users that they like. Moreover, one of the main feature of the system is Food Provider Pages. Any user can create provider pages. Thus, they can promote their menus, add a physical address for people who are interested in. 

## 2.3. User Classes and Characteristics
There are mainly 2 types of users. Ordinary users who can create recipes and food provider pages and moderators who has right to delete spam posts and malicious users to keep system clean. There are conditions to become a moderator such as being a member since 6 months and create at least 20 recipes. A moderator can give this feature any user who makes these requirements. 

## 2.4. Assumptions and Dependencies
**2.4.1.** There are no dependencies regarding the operating system. Application can be use with any operating system with a browser and internet connection.<br/>
**2.4.2.** It is assumed that users have enough knowledge about how to use a web site and what profile, following, like, block means.<br/>
**2.4.3.** It is assumed that users read and write in English.<br/>
**2.4.4.** It is assumed that users have an active email address to complete their membership.

# 3. System Features and Requirements
## 3.1 Functional Requirements:


### 3.1.1 Membership and Accounts
**3.1.1.1.** A user shall be able to signup with by providing a valid email address and password and name.<br/>
**-** Email addresses must be unique while registering, only one membership per email address is allowed.<br/>
**-** Minimum 8-character password should be mandatory for signing up.<br/>
**3.1.1.2.** System shall be able to create a unique username by using user's email address. I.e. for e.ufuk[at]gmail.com username may be eufuk or if there is existing user; username may be eufuk52.<br/>
**3.1.1.3.** A member user shall be able to login with confirmed email address and password.<br/>
**3.1.1.4.** System shall be able to send a verification email to new users to activate their accounts.<br/>
**3.1.1.5.** System shall be able to have a module to reset forgotten passwords.<br/>
**3.1.1.6.** System should send an email to new users when successful signing up comes true.<br/>
**3.1.1.7.** Users shall be able to add/change their profile photos.<br/>
**3.1.1.8.** Users shall be able to modify their name, email address, password and also username.<br/>
**-** As the usernames have to be unique; there must be a validation when user wants to change it.<br/>
**-** As the email addresses are valid, a confirmation email should be sent to new email address when user wants to change email address.<br/>
**3.1.1.9.** System shall let users to delete their membership permanently.<br/>
**3.1.1.10.** System shall be able to provide a personal profile page (url) to members.

### 3.1.2 Feed
**3.1.2.1.** System shall provide a personal feed page as home.<br/>
**3.1.2.2.** Home page consists of followed user's recipes, followed food provider's menus.<br/>
**3.1.2.3.** System should display 10 posts per pages.<br/>
**3.1.2.4.** Next posts should be loaded automatically when user scrolls to the end of the page. <br/>
**3.1.2.5.** System shall add some new recipes and recommended users to vary the feed.<br/>
**3.1.2.6.** For new users who don't follow any user yet, system should display most popular recipes of recent days.

### 3.1.3 Search
**3.1.3.1.** System shall be able to provide a detailed search page to find recipes, menus, food providers and users.<br/>
**3.1.3.2.** An auto-suggestion should be provided when user types the text they will search.<br/>
**3.1.3.3.** Search results should be recipe titles, food provider names, user names.<br/>
**3.1.3.4.** Search results should be limited to max 20 to response fast.<br/>
**3.1.3.5.** System shall be able to list popular recipes if no results found with a "No result found!" warning. 


### 3.1.4 Recipes
**3.1.4.1.** Recipes should have an owner (user).<br/>
**3.1.4.2.** Menu name and provider name should be listed if recipe is posted in a provider page.<br/>
**3.1.4.3.** Recipes should have a name which will be added by user.<br/>
**3.1.4.4.** Recipes should have description about how to cook which will be added by user.<br/>
**3.1.4.5.** Recipes should have ingredients which will be added by user.<br/>
**3.1.4.6.** Recipes may have tags which will be added by user.<br/>
**3.1.4.7.** System shall be able to display nutrients for each ingredients.<br/>
**3.1.4.8.** System shall be able to display total calories.<br/>
**3.1.4.9.** Recipes should have like module with a total liked count.<br/>
**3.1.4.10.** Users should be listed if like count clicked.<br/>
**3.1.4.11.** Recipes should have added time.<br/>
**3.1.4.12.** Users should be able to add comments to recipes.<br/>
**3.1.4.13.** System shall be able to allow users to use smileys in their posts.<br/>
**3.1.4.14.** System shall be able to alert user when any allergies or restriction detected.<br/>


### 3.1.5 Users and Their Functions
**3.1.5.1.** Users shall be able to publish their own recipes.<br/>
**3.1.5.2.** Users shall be able to edit their recipes.
**3.1.5.3.** Users shall be able to add tags to their recipes while publishing.<br/>
**3.1.5.4.** Users shall be able to create new food provider page.<br/>
**3.1.5.5.** Users shall be able to follow both other users and food provider pages.<br/>
**3.1.5.6.** Users shall be able rate food provider pages with 0/5 stars.<br/>
**3.1.5.7.** Users shall be able to like recipes and menus.<br/>
**3.1.5.8.** Users shall be able to comment recipes and menus.<br/>
**3.1.5.9.** Users shall be able define food preferences such as allergies, dietary restrictions.

### 3.1.6 Food Providers
**3.1.6.1.** Food Providers pages can be created by any users.<br/>
**3.1.6.2.** Food Providers should have a name and profile photo.<br/>
**3.1.6.3.** Food providers shall be able to create recipes and add them to menus.<br/>
**3.1.6.4.** Food providers shall be able to add tags to their recipes and menus.<br/>
**3.1.6.5.** Food providers shall have a calendar to show their menus.<br/>
**3.1.6.6.** Food providers shall be able to add menus to their calendars.<br/>
**3.1.6.7.** Food providers shall be able to add gps location data and contact information to their pages.

### 3.1.7 Posting
**3.1.7.1.** Users shall be able to select provider if they have any while creating a recipe.<br/>
**3.1.7.2.** Recipes shall be linked a menu if user have any provider page.<br/>
**3.1.7.3.** Recipes must have at least 1 ingredient.<br/>
**3.1.7.4.** Nutritional values of ingredients should be provided automatically by USDA API.<br/>
**3.1.7.5.** Recipes may have description or cooking details.<br/>
**3.1.7.6.** Users may add tag to recipes.<br/>
**3.1.7.7.** System should recommend tags by the help of wikidata.<br/>
**3.1.7.8.** Every tag must be linked to wikidata by wikidata ID.


### 3.1.8 Settings
**3.1.8.1.** Users should be able to edit their profile names, passwords, avatars.<br/>
**3.1.8.2.** Users should display blocked users.<br/>
**3.1.8.3.** Users should close their accounts.<br/>
**3.1.8.4.** Users should be set their account into private account which can be seen by only friends (mutual following).<br/> 
**3.1.8.5.** User should be able to hide their gender and birthday information.

### 3.1.9 Notification
**3.1.9.1.** System shall be able to show a notification to inform user when any comment added.<br/>
**3.1.9.2.** System shall be able to show a notification to inform user when any like.<br/>
**3.1.9.3.** System shall be able to show a notification to inform user when any follows.<br/>
**3.1.9.4.** System shall be able to show a notification to inform user when any provider rate.<br/>
**3.1.9.5.** System shall be able to show a notification to inform user when a moderator remove their recipes.

### 3.1.10 Moderation
**3.1.10.1.** System shall be able to allow defining moderator user who can remove irreverent recipes and block malicious users.<br/>
**3.1.10.2.** System shall be able to let moderators to block users, delete irrelevant content, add/edit/delete nutritional values.<br/>
**3.1.10.3.** System shall be able to let editors to add/edit/delete nutritional values, translations.<br/>
**3.1.10.4.** To becoming a moderator, users obtain certain requirements: 6-month membership and at least 20 posted recipe.<br/>
**3.1.10.5.** System shall be able to let moderators to authorize other users to become a moderator if they have sufficient competence. 

### 3.1.11 Recommendations
**3.1.11.1.** System shall have a recommendation system for users to discover new recipes and menus.<br/>
**3.1.11.2.** Recommendations should offer most popular recipes and users. Near providers may be recommended.  

## 3.2 Interface Requirements

### 3.2.1 User Interfaces
**3.2.1.1.** System shall have a user-friendly interface.<br/>
**3.2.2.2.** System shall be able to provide both English and Turkish language support.

### 3.2.2 Hardware Interfaces
**3.2.2.1.** Server hard disc capacity should be enough to serve 100k users.<br/>
**3.2.2.2.** A duplicate server for real-time backups shall be configured.

### 3.2.3 Software Interfaces
**3.2.3.1.** System shall be opensource to anyone.<br/>
**3.2.3.2.** System shall be able to communicate third party partners especially wikidata and USDA via appropriate protocols.<br/>
**3.2.3.3.** System should have an optimization system for images.<br/>
**3.2.3.4.** All website output and design such as Html and css should be appropriate to W3C standards.

## 3.3 Non-Functional Requirements

### 3.3.1 Performance Requirements
**3.3.1.1.** System should have a architecture which allows to scale when user number increases. <br/>
**3.3.1.2.** Application page's response should be under 3 seconds.

### 3.3.2 Security Requirements
**3.3.2.1.** System shall have a back-up system for data which collected.<br/>
**3.3.2.2.** System shall be secure about user information data. Data must be encrypted and transferred via HTTPS.<br/>
**3.3.2.3.** System should check sessions if they are active for 1 hours. Otherwise, relogin should be necessary. 
