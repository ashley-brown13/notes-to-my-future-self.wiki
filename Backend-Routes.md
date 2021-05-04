# Backend-Routes
This web app uses the following API routes.

# Notes
* GET /api/users/:userId/notes
* GET /api/users/:userId/notes/:noteId
* POST /api/users/:userId/notes/create
* PATCH /api/users/:userId/notes/:noteId/edit
* DELETE /api/users/:userId/notes/:noteId/delete

# Playlist Notes
* GET /api/users/:userId/playlists
* GET /api/users/:userId/playlists/:playlistId
* POST /api/users/:userId/playlists/create
* PATCH /api/users/:userId/playlists/:playlistId/edit
* DELETE /api/users/:userId/playlists/:playlistId/delete

# Video Notes
* GET /api/users/:userId/videos
* GET /api/users/:userId/videos/:videoId
* POST /api/users/:userId/videos/create
* PATCH /api/users/:userId/videos/:videoId/edit
* DELETE /api/users/:userId/videos/:videoId/delete

# Tags
* GET /api/users/:userId/tags
* GET /api/users/:userId/tags/:tagId
* POST /api/users/:userId/tags/create
* DELETE /api/users/:userId/tags/delete
