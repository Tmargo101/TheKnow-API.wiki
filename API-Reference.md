# API Reference

## Current API Reference (POSTMAN)
[Postman Link](https://documenter.getpostman.com/view/14391954/TzJveGzs)

## /login/

### POST: Login & generate token
Body:
- Username: String
- Password: String

## /logout/

### POST: Logout & invalidate token
Body:
- Token / Username (?)

## /signup/

### POST: Create new user Account
Body:
- Name
- Email
- Password
- Password2

## /collections/

### GET: Get all a user's collections
Header:
- Token: String

### POST: Create new collection
Header:
- Token

Body:
- Collection Name
- Owner (_id)

## /collections/:id

### GET: Get a specific collection
Header:
- Token

Body:
- Collection ID

### PUT: Update a collection
Header:
- Token

Body:
- Collection ID
- Collection Name

### DELETE: Delete a collection
Header:
- Token

Body:
- Collection ID

## /places/

### GET: Get all places in a collection
Header:
- Token

Body:
- Collection ID

### POST: Add a place to a collection
Header:
- Token: String

Body:
- Collection ID:
- Added by: User._id
- Place Name: String
- Place Note: String

## /places/:id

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
- Place ID

## /collections/:id/members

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

Body: 
- User ID