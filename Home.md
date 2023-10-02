# Table of Contents
1. [Intro to Vapor](#vapor-intro)
2. [Database Schema](#database-schema)
3. [Features](#features)
   - [Game Library](#game-library)
   - [Wish-list](#wish-list)
   - [Reviews](#reviews)
   - [Store](#store)
   - [Stretch Goal: User Profile](#user-profile)
   - [Stretch Goal: User Chat](#user-chat)
   - [Stretch Goal: User Friends](#user-friends)
   - [Stretch Goal: Store Search](#store-search)
4. [User Stories](#user-stories)
   - [User Authentication](#user-auth)
   - [Library Management](#library-management)
   - [Wish-list Management](#wish-list-management)
   - [Review Handling](#review-handling)
   - [Store](#store)
   - [Game Details Page](#game-details)

## <a name="vapor-intro"></a>Intro to Vapor:
Vapor is a clone of the popular online game distribution website Steam, developed by Valve Corporation. Vapor utilizes a Flask database and a React frontend in order to emulate an experience similar to steam. Users will be able to make use of a number of features, such as creating accounts, add games to their wish-lists and libraries, and leave reviews for games they own.

## <a name="database-schema"></a>Database Schema:
![Vapor Schema](https://cdn.discordapp.com/attachments/641440669554049034/1158544129425412146/image.png?ex=651ca1cd&is=651b504d&hm=2e57711d604aa42e404047749eb611efc8cb4ed9fc9dcadf72750b82291561b6&)

## <a name="features"></a>Features:

### Game Library
- Users should be able to view all games within their library
- Users should be able to add new games to their library via adding to their cart and "purchasing" from the game's store page.

### Wish-list
- Users should be able to view all games within their wish-list
- Users should be able to add games to their wish-list from the game's store page
- Users should be able to remove games from their wish-list

### Reviews 
- Users should be able to view all reviews for a game on the game's store page
- Users should be able to leave a review for any game in their library
- Users should be able to edit any of their own reviews
- Users should be able to delete any of their own reviews

### Store
- Users should be able to see all the games available on the store page
- Users should be able to add any game not already part of their library to their cart
- Users should be able to remove any game from their cart
- Users should be able to post a new game to the store
- Users should be able to edit the details of any game they have 'developed.'
- Users should be able to delete any game they have developed from the store.

## <a name="user-stories"></a>User Stories:

### <a name="user-auth"></a>User Authentication:
- As a new user, I want to register a new account with my username and email.
- As an existing user, I want to be able to sign in to my account with my username and password.
- As an existing user, I want to have my credentials verified during the sign in process.
- As a user, I want my password to be securely hashed.

### <a name="library-management"></a>Library Management:
- As a user, I want to view all the games within my games library.
- As a user, I want to be able to add new games to my games library through purchasing them in the store.

### <a name="wish-list"></a>Wish-list:
- As a user, I want to be able to see all the games in my wish-list.
- As a user, I want to be able to add new games to my wish-list from the game's store page.
- As a user, I want to be able to remove games from my wish-list.
- As a user, I want any games on my wish-list to be removed upon purchasing the game in question.

### <a name="review-handling"></a>Review Handling:
- As a user, I want to be able to see all reviews for a game on its store details page.
- As a user, I want to be able to add a review to any game in my games library.
- As a user, I want to be able to edit any review I have posted.
- As a user, I want to be able to delete any review I have posted.

### <a name="store"></a>Store:
- As a user, I want to be able to see all the games available in the store.
- As a user, I want to be redirected to a game details page upon clicking any game from the store.
- As a user, I want to be able to list a new game on the store.
- As a user, I want to be able to edit the details of any game I have listed on the store.
- As a user, I want to be able to delete any game I have listed from the store.

### <a name="game-details"></a>Game Details Page:
- As a user, I want to be able to see all the details of a game on its store page.
- As a user, I want to be able to add any unowned game to my cart from its store details page.