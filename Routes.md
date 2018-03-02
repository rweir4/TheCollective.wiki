# Frontend:
### General:
* /login
* /signup
* /feed
### Users:
* /api/users/:userId
* /api/pins/new - create a pin
* /api/pins/:pinId - show pin
* /api/pins/:pinId/edit - update pin
### Board:
* /api/board/new - create a board
* /api/boards/:boardId - show board
* /api/boards/:boardId/edit - update board

# Backend:
### Users:
* GET /api/users - returns user information for the user search feature
* POST /api/users - sign up

### Pins:
* GET /api/pins - returns all pins
* GET /api/pins/:id - returns a pin
* POST /api/pins - creates a pin
* PATCH /api/pins/:id - edit a pin
* DELETE /api/pins/:id - remove a pin

### Boards:
* GET /api/boards - returns all boards
* GET /api/boards/:id - returns a board
* POST /api/boards - creates a board
* PATCH /api/boards/:id - edit a board
* DELETE /api/boards/:id - remove a board
