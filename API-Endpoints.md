## Users: (/users)
* /register (POST)
* /login (POST)

## ToDoLists (/lists)
### All
* / (POST) (Create a list (name and users))
* / (GET) (Gets all your lists)
### Single
* /{id} (GET) (Gets a single list)
* /{id} (PATCH) (Updates a list (name and/or users))
* /{id} (DELETE) (Disables a list) (low priority)

## ToDoListItem (/items)
* / (POST) (Creates an item)
* /{id} (PATCH) (Updates an item (Text, Completed or Order))
* /{id} (DELETE) (Disables an item) (low priority)
