# API-Routes
- This web app uses the following API routes to dynamically update the page.

## users
- POST /api/users - Sign Up
- GET /api/userId/bookmarkedEvents - Get users' bookmarked events
- GET /api/userId/purchasedTickets - Get users' purchased tickets

## sessions
- POST /api/session - Log In
- DELETE /api/session - Log Out

## bookmarks
- POST /api/bookmarks/create - Bookmark event
- DELETE /api/bookmarks/delete - Delete a bookmark

## events
- GET /api/events/category/:id - Get events in certain category
- GET /api/events/search/:searchString - Get events match the searchSting
- GET /api/events/:id - Get a single event
- GET /api/events/:id/tickets - Get all ticket options of an event

## purchases
- POST /api/purchases/create - create a ticket purchase order 