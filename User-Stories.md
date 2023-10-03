### <a name="user-auth"></a>User Authentication:
- As a new user, I want to register a new account with my username and email from a signup modal.
- As an existing user, I want to be able to sign in to my account with my username and password through a login modal.
- As an existing user, I want to have my credentials verified during the sign in process.
- As a user, I want my password to be securely hashed.

### <a name="library-management"></a>Library Management:
- As a user, I want to view all the games within my games library at the /library/:userId page.
- As a user, I want to be able to add new games to my games library through adding them to my cart at the /store/:gameId page and checking out at the /cart/:userId page.

### <a name="wish-list"></a>Wish-list:
- As a user, I want to be able to see all the games in my wish-list at the /wish-list/:userId page.
- As a user, I want to be able to add new games to my wish-list from the /store/:gameId page.
- As a user, I want to be able to remove games from my wish-list on the /wish-list/:userId page.
- As a user, I want any games on my wish-list to be removed upon purchasing the game in question from the /store/:gameId page.

### <a name="review-handling"></a>Review Handling:
- As a user, I want to be able to see all reviews for a game on the /store/:gameId page.
- As a user, I want to be able to add a review to any game in my games library on the /store/:gameId page.
- As a user, I want to be able to edit any review I have posted on the /store/:gameId page.
- As a user, I want to be able to delete any review I have posted on the /store/:gameId page.

### <a name="store"></a>Store:
- As a user, I want to be able to see all the games available in the store at the /store page.
- As a user, I want to be redirected to a game details page /store/:gameId upon clicking any game from the /store page.
- As a user, I want to be able to list a new game on the /store page.
- As a user, I want to be able to edit the details of any game I have listed on the store at the /store/:gameId page.
- As a user, I want to be able to delete any game I have listed from the store at the /store/:gameId page.

### <a name="game-details"></a>Game Details Page:
- As a user, I want to be able to see all the details of a game on its /store/:gameId page.
- As a user, I want to be able to add any unowned game to my cart from its /store/:gameId page.

### <a name="cart"></a>User Cart:
- As a user, I want to be able to view all games in my /cart/:userId page.
- As a user, I want to be able to remove any games from my cart in my /cart/:userId page.
- As a user, I want to be able to checkout with the games in my /cart/:userId page and have them added to my /library/:userId page.