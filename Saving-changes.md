## Database structure

There are two types of changes in the database:
1. `main changes` - this is a database which contains final data which can be imported to the OSM. Each object in the database has its own history.
1. `local changes` - when the user modifies something on the map it will be automatically saved as a local modification

## Saving flow

There is the following flow for saving changes:
1. **Data initialization** - when the data was uploaded by the [uploader](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#uploader)
1. **User modification (local)** - when the [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) made a modification it will be automatically saved. This type of data can be removed by the user.
1. **User saved data (saved)** - when the editor pressed on `Save` button, the data will be marked as saved and the [supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) will be informed about that
1. **Supervisor checked data (checked)** - supervisor needs to accept user modifications
1. **Supervisor uploaded data (uploaded)** - supervisor is able to push data into the OpenStreetMapServer