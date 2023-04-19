
# Tags API
The `/tags` route is related to handling CRUD (Create, Read, Update, Delete) operations for a tag object. The tag object is for filling search terms.

## GET /

**URL** : `/tags` 

**Method** : `GET` 

This route is used to get a set of tags from the database. It can be used with a search query parameter to filter the results by tags starting with or containing the search term.

- Query parameter:
    -  search: specifies the search term to filter the tags by.
-  Response: Returns an array of tag objects sorted by relevance to the search term. Example response:

```
[
	{"tag": "grass"},
	{"tag": "interior"},
	...
]
```
## POST /

**URL** : `/tags` 

**Method** : `POST` 

This route is used to add a new tag to the database.
-   Request body:
    -   tag: specifies the tag string to add.
-   Response: Returns the added tag object.
-   Example response:

`{ "tag": "new tag" }`
