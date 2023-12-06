
# ShotFinder API 

The ShotFinder API provides endpoints for managing frames and tags. The Open Endpoints section of the API documentation lists the available endpoints that can be accessed.

## Open Endpoints

* [Frames](wiki/Frames-API) :
	*  `GET /frames/`
	*  `GET /frames/:id`
	*  `POST /frames/`
	*  `PATCH /frames/:id`
	*  `DELETE /frames/:id`
* [Tags](wiki/Tags-API) :
	* /tags
		* `GET     - Retrieve filtered tags`
		* `POST    - Create a new tag`

	* /tags/{tagId}
		* `GET     - Retrieve details of a specific tag`
		* `PUT     - Update details of a specific tag`
		* `DELETE  - Delete a specific tag`

* [Users]() :
	* /users
		* `GET     - Do nothing`
		* `POST    - Create a new user`

	* /users/{userId}
		* `GET     - Retrieve details of a specific user`
		* `PUT     - Update details of a specific user`
		* `DELETE  - Delete a specific user`

	* /users/{userId}/favorites
		* `GET     - Retrieve favorite frames for a specific user`
		* `POST    - Add a frame to a user's favorites`

	* /users/{userId}/favorites/{frameId}
		* `DELETE  - Remove a frame from a user's favorites`
