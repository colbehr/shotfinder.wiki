# Frames API
The `/frames` route is related to handling CRUD (Create, Read, Update, Delete) operations for a frame object, which includes properties such as frameURL, movieInfo and tags.

## GET / 
**URL** : `/frames/`

**Method** : `GET`


This route is used to search for frames in the database based on a search query or to populate the front page without a search query.
 - Query parameters:
	 -  page: (optional) specifies the page number of the search results (default is 1).
     -  limit: (optional) specifies the number of results per page (default is 35).
     -  search: (optional) specifies the search query (default is an empty string).
     -  sort: (optional) specifies the sorting order for the search results (default is by upload date).
- Response:
        Returns an object containing an array of frames that match the search query, the total number of frames found, the current page number, and the limit per page.
 - Example response:    
```
    {
       "error": false,
       "num_found": 10,
       "page": 1,
       "limit": 35,
       "frames": [... list of frame objects ...]
    }
```
## GET /:id

**URL** : `/frames/:id`

**Method** : `GET`

This route is used to get a specific frame from the database.
- Path parameter:
	- id: specifies the ID of the frame to retrieve.
- Response:
Returns the frame object.
 - Example response:  
```
    {
       "_id": "...",
       "frameURL": "...",
       "movieInfo": {...},
       "tags": [...],
       "uploadDate": "...",
       "updateDate": "..."
    }
```

## POST /

**URL** : `/frames/`

**Method** : `POST`

This route is used to upload a new frame to the database and server.
- Request body:
   - file: (required) specifies the image file to upload.
   - title: (required) specifies the title of the movie.
   - imdb: (required) specifies the IMDB ID of the movie.
   - year: (required) specifies the year of the movie's release.
   - type: (required) specifies the type of the movie (e.g. movie, TV series).
   - director: (optional) specifies the name of the movie's director.
   - cinematographer: (optional) specifies the name of the movie's cinematographer.
   - editor: (optional) specifies the name of the movie's editor.
   - setDesigner: (optional) specifies the name of the movie's set designer.
   - colorist: (optional) specifies the name of the movie's colorist.
   - makeup: (optional) specifies the name of the movie's makeup artist.
   - wardrobe: (optional) specifies the name of the movie's wardrobe designer.
   - tags: (required) specifies an array of tags associated with the frame.
- Response:
Returns the newly created frame object.
- Example response:
```
    {
       "_id": "...",
       "frameURL": "...",
       "movieInfo": {...},
       "tags": [...],
       "uploadDate": "...",
       "updateDate": "..."
    }
```

## PATCH /:id

**URL** : `/frames/:id`

**Method** : `PATCH`

This route is used to update an existing frame in the database.
- Path parameter:
    - id: specifies the ID of the frame to update.
- Request body:
    - movieInfo: (optional) specifies the updated movie information.
    - tags: (optional) specifies the updated tags for the frame.
- Response:
Returns the updated frame object.
- Example response:
    
```
{
   "_id": "...",
   "frameURL": "...",
   "movieInfo": {...},
   "tags": [...],
   "uploadDate": "...",
   "updateDate": "..."
}
```

## DELETE /:id

**URL** : `/frames/:id`

**Method** : `DELETE`

This route is used to delete a specific frame from the database.
- Path parameter:
    - id: specifies the ID of the frame to delete.
- Response:
    Returns a message indicating that the frame has been deleted.
- Example response:
```
{
   "message": "Deleted Frame"
}
```
