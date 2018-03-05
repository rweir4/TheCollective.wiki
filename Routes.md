# Frontend:
### General:
* /login
* /signup
* /feed
### Users:
* /api/users
* /api/users/:userId
### Items
* /api/items/new - create a item
* /api/items/:itemId - show item
* /api/items/:itemId/edit - update item
### Collection:
* /api/collection/new - create a collection
* /api/collections/:collectionId - show collection
* /api/collections/:collectionId/edit - update collection

# Backend:
### Users:
* GET /api/users - returns user information for the user search feature
* GET /api/users/:id - returns user information for single user
* POST /api/users - sign up

### Items:
* GET /api/items - returns all items
* GET /api/items/:id - returns a item
* POST /api/items - creates a item
* PATCH /api/items/:id - edit a item
* DELETE /api/items/:id - remove a item

### Collections:
* GET /api/collections - returns all collections
* GET /api/collections/:id - returns a collection
* POST /api/collections - creates a collection
* PATCH /api/collections/:id - edit a collection
* DELETE /api/collections/:id - remove a collection