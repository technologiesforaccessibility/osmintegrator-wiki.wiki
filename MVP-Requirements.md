# Introduction

View [[Permissions and Roles]] page before reading this article.

Before all features will be implemented the term `Manually` was used to point to a system section that has to be executed by the programmer.

# MVP Requirements

## Level 1

### Editor

- `Anonymous user` is able to register to the application and reset the password
- `Editor` is able to log in and log out to/from the application
- `Editor` is able to view assigned tiles
- `Editor` is able to load stops from specific tile and display them on the map
- `Editor` is able to connect `GTFS` and `OSM` stops and deletes added and existing connections
- `Editor` is able to inform the Supervisor that something is wrong in a specific location
- `Editor` is able to send a message in the case of problems at any time of using the application including registering
- `Editor` is able to save the changes and inform the `Supervisor` that the work at a specific tile has been finished

### Supervisor

- `Supervisor` is able to display all tiles with assigned users
- `Supervisor` is able to assign and remove users to specific tiles
- `Supervisor` is able to verify `Editor's` work

### System

- Import from `GTFS` and `OSM` is performed manually
- Export to `OSM` is performed manually
- The database is prepared for Editor's changes and also imports from GTFS and OSM
- Application is in Polish language

# Links

[What is MVP?](https://en.wikipedia.org/wiki/Minimum_viable_product)
