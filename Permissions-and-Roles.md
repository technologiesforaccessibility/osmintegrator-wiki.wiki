# Introduction

This chapter contains information about what is a specific role and who can assign it.

# Roles

## Everyone (Anonymous)

It's a user who hasn't an account in our system.
Anonymous user is able to:

* Register a new account
* Log in to the application
* Reset password

## User

It's an authenticated (logged in) user. Logged in user is able to:

* (not included in MVP-L1) Change the email address
* (not included in MVP-L1) Change password
* (not included in MVP-L1) Change user name
* (not included in MVP-L1) See assigned roles

The `User` role doesn't require any additional role assigned to the backend API. Every registered user has a `User` role by default.
Read more about the `User` role on [[User Flow]] page.

## Editor

It's a user who can perform the editor's actions like connect stops, insert comments, etc. The editor is able to:

* See assigned tiles and choose a tile to edit
* Inform Supervisors that work on the particular tile has been finished
* Add and remove the connection between OSM and GTFS stop
* Add, edit and remove a note
* Look at the stop and connection details
* (not included in MVP-L1) Add, remove, and modify OSM and GTFS stop including properties and position

Read more about the `Editor` role on [[Editor Flow]] page.

## Supervisor

The supervisor is able to:

* Verify editor's changes by approving connections on all of the tiles
* Add and remove editor to the tile
* Add or remove the `Editor` role to the user

Read more about the `Supervisor` role on [[Supervisor Flow]] page.

## (not included in MVP-L1) Coordinator

The coordinator is able to:

* Add or remove `Editor` and `Supervisor` roles
* Push modified data from a particular tile to the OSM server

Read more about the `Coordinator` role on [[Coordinator Flow]] page.

## (not included in MVP-L1) Uploader

* The uploader is able to upload a GTFS public transport file to the server.

Read more about the `Uploader` role on [[Uploader Flow]] page.

## (not included in MVP-L1) Admin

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

The above table also determines what options are visible when the user clicks on the `Roles Management` button in the user interface.

# User interface visibility

## Main page

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Home button** | ✅ | ✅ | ✅ | |
| **Logout button** | ✅ | ✅ | ✅ | |
| **Change language** | ✅ | ✅ | ✅ | |
| **Profile button** | ✅ | ✅ | ✅ | |
| **Contact button** | ✅ | ✅ | ✅ | |
| **Management dashboard button** | ⛔️ | ⛔️ | ✅ | |
| **Assigned tiles** | ⛔️ | ✅ | ⛔️ | |
| **All tiles** | ⛔️ | ⛔️ | ✅ | |

### Profile page

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Change passowrd** | ✅ | ✅ | ✅ | Not included in MVP-L1 |
| **Change uername** | ✅ | ✅ | ✅ | Not included in MVP-L1 |
| **Change email** | ✅ | ✅ | ✅ | Not included in MVP-L1 |
| **Assinged roles** | ✅ | ✅ | ✅ | Not included in MVP-L1 |

## Edit tile mode

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **View stops button** | ⛔️ | ✅ | ✅ | |
| **Connections button** | ⛔️ | ✅ | ✅ | |
| **Note button** | ⛔️ | ✅ | ✅ | |
| **Approve connection button** | ⛔️ | ⛔️ | ✅ | |
| **Back to tile view mode** | ⛔️ | ⛔️ | ✅ | |
| **Work Finished** | ⛔️ | ✅ | ✅ | |

### View stops

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Property grid when clicks on stop** | ⛔️ | ✅ | ✅ | |

### Connections

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **View connections** | ⛔️ | ✅ | ✅ | |
| **Add connection** | ⛔️ | ✅ | ✅ | |
| **Remove connection** | ⛔️ | ✅ | ✅ | |

### Note

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Add note** | ⛔️ | ✅ | ✅ | |
| **Remove note** | ⛔️ | ✅ | ✅ | |
| **Edit note** | ⛔️ | ✅ | ✅ | Not included in MVP-L1 |
| **Approve note** | ⛔️ | ⛔️ | ✅ | |
| **Reject note** | ⛔️ | ⛔️ | ✅ | |

### Approve

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Approve connection** | ⛔️ | ⛔️ | ✅ | |
| **Remove approved connection** | ⛔️ | ⛔️ | ✅ | |
| **Unapprove connection** | ⛔️ | ⛔️ | ✅ | Not included in MVP-L1 |

## Management dashboard

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Assign user to tile panel** | ⛔️ | ⛔️ | ✅ | |
| **Assign role panel** | ⛔️ | ⛔️ | ✅ | |

### Assign user to tile

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Not assigned tiles** | ⛔️ | ⛔️ | ✅ | |
| **Assigned tiles** | ⛔️ | ⛔️ | ✅ | |
| **Selected tiles** | ⛔️ | ⛔️ | ✅ | |
| **User assigned to tile** | ⛔️ | ⛔️ | ✅ | |
| **Add user to tile** | ⛔️ | ⛔️ | ✅ | |
| **Remove user from tile** | ⛔️ | ⛔️ | ✅ | |

### Roles management

| Role | `User` | `Editor` | `Supervisor` | `Comment` |
| :--- | :---: | :---: | :---: | :---: |
| **Display roles for the user** | ⛔️ | ⛔️ | ✅ | |
| **Assign roles for the user** | ⛔️ | ⛔️ | ✅ | |
| **Remove roles from the user** | ⛔️ | ⛔️ | ✅ | |