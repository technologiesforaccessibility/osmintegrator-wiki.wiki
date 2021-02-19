# Information

Authorization: `Registered user`

Credentials: `superviosr`

All operations requires [supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) role.

# The flow

## Confirm changes

URL: `/Editor/Confirm/Connection/<id>` or `/Editor/Confirm/Stop/<id>`

* The supervisor is able to see a checkbox when clicks on the connection
* (optional) The supervisor is able to see a checkbox when clicks on stops modified by the editor
* The supervisor is able to check and uncheck a checkbox
* Confirmed object changed its colour on the map to green. This will give information for the supervisor that the object was confirmed.

## Upload changes

URL: `/Editor/Upload`

* The supervisor is able to click on the `Upload` button to upload changes to OpenStreetMap server
* The supervisor cannot perform `Upload` if there were not confirmed changes

## Elevate user rights

URL: `/Roles/Elevate`

* The supervisor is able to add or remove [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) role to the [user](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#user)

## Add area to the user

URL: `/Roles/Area`

* The supervisor is able to assign area to the user
* The supervisor is able to remove area from the user

## (optional) Add user to the group

URL: `/Roles/Group`

* One supervisor can have multiple editors. One editor can be assigned to multiple supervisors.

## Access to all of the areas

URL: `/Editor/Area/`

* The supervisor is able to open all of the areas
* If the area is edited or supervised by another user, the supervisor cannot open that area

## Area details

URL: `/Editor/Area/<id>`

* The supervisor is able to see the area details
  * Assigned users
  * Number of stops
  * Number of connections
  * Number of confirmed connections and stops