# Introduction

This chapter contains information about what is a specific role and who can assign it.

# Roles

## Everyone (Anonymous)

It's a user who hasn't an account in our system.
Anonymous user is able to:

* Register a new account
* Login to the application
* Reset password

## User

It's authenticated (logged in) user. Logged in user is able to:

* Change the email address
* Change password
* (optional) Change user name

The `User` role doesn't require any additional role assigned to the backend API. Every registered user has a `User` role by default.
Read more about the `User` role on [[User Flow]] page.

## Editor

It's a user who can perform the editor's actions like connect stops, insert comments, etc. The editor is able to:

* Choose an area to edit
* Add and remove the connection between OSM and GTFS stop
* Look at the stop and connection details
* Place comment on the map
* (optional) Add, remove, and modify OSM and GTFS stop including properties and position

Read more about the `Editor` role on [[Editor Flow]] page.

## Supervisor

The supervisor is able to:

* Verify editor's changes by approving modified stops and connections on every area
* Assign an area to the editor
* Push verified data to the OSM server
* Add or remove users with the `Editor` role

Read more about the `Supervisor` role on [[Supervisor Flow]] page.

## Coordinator

The coordinator is able to:

* Add or remove users with the `Editor`, `Supervisor` and `Coordinator` role

Read more about the `Coordinator` role on [[Coordinator Flow]] page.

## Uploader

* The uploader is able to upload a public transport file to the server.

Read more about the `Uploader` role on [[Uploader Flow]] page.

## Admin

It's a superuser that has the widest range of permissions in the `OsmIntegrator` application:

* assign `Editor`, `Supervisor`, `Coordinator` and `Uploadedr` role as well as `Admin`
* has access to all of the API parts of the system

# Roles assignment

This table contains information about permissions to roles assignment:

| Role | Can assign `Editor` | Can assign `Supervisor` | Can assign `Coordinator` | Can assign `Uploader` | Can assign `Admin` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **User** | ⛔️ | ⛔️ | ⛔️ | ⛔️ | ⛔️ |
| **Editor** | ⛔️ | ⛔️ | ⛔️ | ⛔️ | ⛔️ |
| **Supervisor** | ✅ | ⛔️ | ⛔️ | ⛔️ | ⛔️ |
| **Coordinator** | ✅ | ✅ | ⛔️ | ⛔️ | ⛔️ |
| **Uploader** | ⛔️ | ⛔️ | ⛔️ | ⛔️ | ⛔️ |
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ |

The above table also determines what options are visible after the user clicks on the `Roles Management` button in the user interface.

# User interface visibility

Each role can see different parts of the user interface. The below table presents what can be seen by which user:

| Role | `User` | `Editor` | `Supervisor` |
| :--- | :---: | :---: | :---: |
| **Logout button** | ✅ | ✅ | ✅ |
| **Profile button (1) ** | ✅ | ✅ | ✅ |
| **Logout button** | ✅ | ✅ | ✅ |
| **Managment dashboard button** | ⛔️ | ⛔️  | ✅ |
| **Tiles (2) ** | ⛔️ | ✅ | ✅ |
| **View stops button (3) ** | ⛔️ | ✅ | ✅ |
| **Connections button (3) ** | ⛔️ | ✅ | ✅ |
| **Add note button (3)** | ⛔️ | ✅ | ✅ |
| **Approve button (3)** | ⛔️ | ⛔️  | ✅ |
| **Back to all tiles view button (3)** | ⛔️ | ✅ | ✅ |
| **Work finished button (3)** | ⛔️ | ✅ | ✅ |
| **Contact button. (4)** | ✅ | ✅ | ✅ |


Note

1. `Profile button` gives access to changing password and email
2. `Tiles` are displayed the same way for `Supervisor` and `Editor`. It's the same method but according to the privileges returns different tiles.
3. All options marked with the number `3` will be displayed after the user clicks on a specific tile.
4. `Contact button` redirects to google docs contact form

