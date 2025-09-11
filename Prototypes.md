## User Flow Diagram

* Dean Trojanowski

<img width="882" height="755" alt="User flow" src="https://github.com/user-attachments/assets/1e18cce2-eb6c-4fb1-96a7-b2ec34811132" />

<hr>

## Home Screen
* Joshua Preuss

### Features
* Users can swipe left and right on restaurants. (Similar to the Tinder app)
* Users can leave reviews on restaurants, which impact future recommendations (posting photos)
* The software says whether a restaurant delivers or picks up
* Reservation & Waitlist Support – Direct booking or joining waitlists at participating restaurants.
* Users can create a "wishlist/bucketlist" of places they want to try, and can check off places they've tried since using the app

### Scenarios
* A user opens the app and is shown a restaurant's profile. After reading the description they swipe right on the restaurant, and it is added to their likes page
* After looking through the details screen, the user clicks the menu button and is taken to the menu screen, where they can browse the restaurant's menu. They then return to the details screen and check the reviews by clicking the "Reviews" button.
* The user swipes left on every restaurant they are given, eventually they exhaust all possible options that fit their preferences and are taken to the fail state screen where they can edit their preferences or go through the list again.


<img width="720" height="445" alt="Screenshot 2025-09-07 183820" src="https://github.com/user-attachments/assets/3debc418-703f-4e5e-b22c-9cab46909407" />


<hr>


## Create Account
* Diego Ruiz Valencia

### Features
* User can create an account
* Users can put their preferred email
* Users can set a preferred password

### Scenarios
* A user types their email and password in and clicks create account. 
* User types an email that is already being used and is given the opportunity to try another one

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/f741235c-02dc-4a73-9f3a-57a98083e19c" />

<hr>

## Confirm Email

* Diego Ruiz Valencia & Dean Trojanowski

### Features
* Users are sent a code to their email 
* User can resend confirmation code
 

### Scenarios
* User inputs an invalid confirmation code
* A user creates a new account and they are sent a confirmation code in their email


<img width="592" height="568" alt="image" src="https://github.com/user-attachments/assets/30836592-28d3-4948-ac59-70fdfd01f3c1" />


<hr>


## Add Restaurant To Bucket List
* LeighAnna Valenzuela

### Features
* This is the feature for the bucket list. The user can add a restaurant to a bucket list. The bucket list will have an option where you can check your items. If a user does not have a bucket list, they are prompted to create one

### Scenarios
* A user searches for a resturant and clicks the button to add it to their bucket list
* The user does not currently have a bucket list so they click the option to create a new one
* A user visits a resturant on their bucket list so they go into the list and check off the resturant

<img width="467" height="323" alt="Screenshot 2025-09-07 195309" src="https://github.com/user-attachments/assets/fa8693bb-072b-42e6-899d-547dd09ae63f" />

<hr>

## Friends List Page
* LeighAnna Valenzuela

### Features
* This page is for viewing your friends list; you can also add more friends. If adding more friends, you are redirected to the QR code, text code, or another way to add friends.

### Scenarios
* A user has friends and can click their friends to see restaurants their friends have liked
* A user without friends can add more friends

<img width="160" height="298" alt="Screenshot 2025-09-07 195359" src="https://github.com/user-attachments/assets/4babd1bb-5886-4bd0-94d0-53ac5e7e2762" />


<hr>

## Creating a Restaurant Page
* LeighAnna Valenzuela

### Features
* These are the screens for creating a restaurant account. For the restaurant accounts, you can sign in, create a new one, or claim an existing restaurant. When creating a restaurant, you are prompted with information to add (name, number, email, tags, price, bio, pics. If you are trying to create a new restaurant but it already exists, you will be prompted to sign in instead. 

### Scenarios
*  A restaurant can claim their restaurant
*  A restaurant can create a new account for their restaurant
* If a restaurant account is already taken, the restaurant owner can sign into their restaurant 

<img width="808" height="422" alt="Screenshot 2025-09-07 195837" src="https://github.com/user-attachments/assets/bb174725-f4a7-42dc-af35-8f1cd739da72" />

<hr>

## Creating/Joining Groups
* Diego Ruiz Valencia
### Features
* Users can have a friends list, send code, and recommend based on what y'all like
### Scenarios
* A group of friends create a group in the app by scanning the QR code and are given recommendations based off of what they all like
* The QR code fails to scan; in this case they are given an error message and are asked to try scanning again or enter the group code manually
* The code was typed incorrectly; in this case they are given an error message and prompted to try the code agian
<img width="778" height="254" alt="image" src="https://github.com/user-attachments/assets/2b8dd116-5aae-4a07-a0f4-0790c950dd1e" />

<hr>

## Quick Snack Finder/I'm Feeling Lucky
* Scott Mattera
### Features
* I'm feeling lucky button that recommends a completely random restaurant, not based on user preferences
* Quick snack finder - A one-tap “I just need something fast” option to locate quick grab-and-go foods
### Scenarios
* The user has absolutely no idea what they want to eat, so they leave it up to chance and press the "I'm Feeling Lucky" button and are given a completely random restaurant in their area.
* The user wants something quick to eat near them so they click the "Quick Snack" button and are given the closest and fastest restaurant to them
<img width="855" height="419" alt="quick snack " src="https://github.com/user-attachments/assets/5b110410-26bf-4f32-8bf6-81eae42c1dba" />

<hr>


## Edit Account Preferences / profile quiz
* Scott Mattera
### Features
* Users can input what kind of food they'd like, don't like, are allergic to, and how they are feeling
* Software uses AI to create a general profile based on past preferences (quiz-type thing)

### Scenarios
* When a user signs up for the app, they are prompted with a quiz to allow users to enter their preferences. These are used by the AI to find them restaurants
* A user wants to change their preferences to get a different search so they navigate to the change preferences screen and change them
* A user could enter too many preferences, and the app can not find them a restaurant, at this point they would be prompted to change the preferences. 
<img width="665" height="491" alt="image" src="https://github.com/user-attachments/assets/6aea0704-d95d-4327-9900-149581bd7d79" />

## User Profile
* Joshua Preuss
### Features
* Users can create a Personal Profile (social media style [bio, likes, etc...])
### Scenarios
* A user creates their profile and allows their friends to see all the restaurants they have been to, their likes, dislikes, reviews and more
* A user goes to a restaurant and loves it so much that they leave a 5 star review, this review is visible on their public profile
<img width="220" height="344" alt="image" src="https://github.com/user-attachments/assets/285b1337-5993-4f76-8a0a-a01c9dc827cc" />

## Filters
* Diego Ruiz Valencia
### Features
* Users can filter bars, restaurants, clubs, and star ratings
### Scenarios
* A user clicks the filter icon to refine their search for a specific session without changing their overall preferences
* A user uses the filter to search for more than just restaurants, when they want to go to a bar or a club

<img width="275" height="535" alt="image" src="https://github.com/user-attachments/assets/61d75a11-0c05-4869-b59a-c3f5d8e950c5" />

