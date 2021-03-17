# API Reference


## /login/

### POST: Login & generate token
Body:
- Username: String
- Password: String

## /logout/

### POST: Logout & invalidate token
Body:
- Token / Username (?)

## /collections/

### GET: Get all a user's collections
Header:
- Token: String

### POST: Create new collection
Header:
- Token

Body:
- Collection Name

## /collections/:id

### GET: Get a specific collection
Header:
- Token

Body:
- Collection ID

### PUT: Update a collection
- Token
- Collection ID
- Collection Name

### DELETE: Delete a collection
- Token
- Collection ID

## /collections/:id/places/

### GET: Get all places in a collection
- Token
- Collection ID

### POST: Add a place to a collection
- Token
- Collection ID
- Place Name
- Place Address
- Place URL
- Place Note

## collections/:id/places/:id

### ​GET: Get a specific place from a collection
- Token
- Collection ID
- Place ID

### PUT: Update a place's information
Header:
- Token

Body:
- Collection ID (?)
- Place ID

### DELETE: Delete a specific place
Header:
- Token

Body:
- Collection ID (?)
- Place ID

## /collections/:id/users

### ​GET: Get all users in a collection
Header:
- Token

### POST: Add a user to a collection
Header:
- Token

Body:
- User ID

### DELETE: Remove a user from a collection
Header:
- Token