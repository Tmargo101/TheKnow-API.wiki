# API Reference


## /login/

### POST: Login & generate token
_Body Params:_
- Username - String
- Password - String

## /logout/

### POST: Logout & invalidate token
- Token / Username (?)

## /collections/

### GET: Get all a user's collections
- Token

### POST: Create new collection
- Token
- Collection Name

## /collections/:id

### GET: Get a specific collection
- Token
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
- Token
- Collection ID (?)
- Place ID

### DELETE: Delete a specific place
- Token
- Collection ID (?)
- Place ID

## /collections/:id/users

### ​GET: Get all users in a collection
- Token

### POST: Add a user to a collection
- Token
- User ID

### DELETE: Remove a user from a collection
- Token