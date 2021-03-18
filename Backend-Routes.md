## HTML
*  GET / Static Pages Controller, #root

## API Endpoints

## users
*  POST  /api/users  - sign up 

## session
*  POST  /api/session - log user in
*  DELETE  /api/session - log user out

## meditations
*  GET  /api/meditations/:id - returns a single meditation for 'meditation player'

## users_packs
*  GET  /api/users/packs - user packs index
*  POST  /api/users/packs/:id - adds a meditation pack to user's dashboard
*  DELETE  /api/users/packs/:id - removes a meditation pack from user's dashboard

## my_packs
*  POST  /api/users/packs/:id - creates a custom 'MyPack' for a user
*  PATCH  /api/users/packs/:id/meditations/:id - updates by adding a meditation to custom user 'MyPack'
*  DELETE  /api/users/packs/:id/meditations/:id - removes a meditation from custom user 'myPack'

## packs
*  GET  /api/packs/ - 'Discover' page, returns all meditation packs for a user
*  GET  /api/packs/:id - meditation pack info (Show) page
