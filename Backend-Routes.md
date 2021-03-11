## HTML
*  GET / Static Pages Controller, #root

## API Endpoints

## users
*  GET  /api/users/:id - returns user page
*  POST  /api/users  - sign up 

## session
*  POST  /api/session - log user in
*  DELETE  /api/session - log user out

## articles
*  GET  /api/articles - returns all articles
*  GET  /api/articles/:id - returns a single article

## meditations
*  GET  /api/meditations - returns all meditations/meditation packs
*  GET  /api/meditations/:id - returns a single meditation/pack

## discover
*  GET  /api/user/discover/ - returns all meditation packs in user's 'Discover' page
*  GET  /api/user/discover/:id - retrieves a meditation from user's 'Discover' page
*  POST  /api/user/discover/:id - adds a meditation pack to user's 'Discover' page
*  DELETE  /api/user/discover/:id  - removes a pack from a user's 'Discover' page
