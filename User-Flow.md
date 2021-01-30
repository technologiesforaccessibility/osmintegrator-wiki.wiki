# Information

* elements marked as `Optional` will not be implemented in the first place
* "Snack" is a message bar which appears on a top or a bottom of a page. It usually contains information for a user.

# User Flow
## Main Page

URL: `/`

Authorization: `Everyone`

Credentials: `Not required`

* there is a map view which can be scroll or zoom in and out (just a regular Leaflet component)
* there is a button `Login` or just an icon. When the button was pressed user will be redirected to the `Login Page`
* if the user is logged-in he will be redirected to `Editor Page` (token will be saved as a cookie or something similar)

## Login Page

URL: `/login`

Authorization: `Everyone`

Credentials: `Not required`

* email field
  * regex validation
* password field
  * password policy is required - at least 8 characters
* Login button - returns an error if there were some problems or redirects to `Editor Page` if succeed
* (optional) Register button redirects to `Register Page`
* Forgot Password button redirects to `Forgot Password Page`

## (optional) Register

URL: `/register`

Authorization: `Everyone`

Credentials: `Not required`

* username - unique user name with at least 8 characters
* email - unique email address, validated by regex
* password - at least 8 characters password with stars hiding inserted characters
* `Register` button validates if username and email are unique and if there were no problems with password. If an error appears the message will be displayed on the `Register Page`, if succeed the snack message "User successfully registered. Receive an email to confirm registration." appears.
* `Back` button redirects to `Login Page`

## Forgot Password Page

URL: `/forgot-password`

Authorization: `Everyone`

Credentials: `Not required`

* email field - insert unique email address
* `Send button` - validate if the email is proper and exists in database then sends a confirmation email. If succeed the snack with message "Receive an email to reset password" appears.

## Reset Password Page

Redirect from email

URL: `/reset-password` + `token` and `email`

Authorization: `Everyone`

Credentials: `Not required`

* insert password field - at least 8 characters
* confirm password field
* `Save button` - validates if passwords are with proper length and if they are the same. If succeed redirects to the `Login Page` with `Snack` information that "Password has been changed".
* `token` should expire after few hours

## Editor page

URL: `/editor`

Authorization: `Registered user`

Credentials: `user`, `supervisor`, `coordinator`, `uploader`

* User icon in the right upper corner. When the user clicks on that icon he will be redirected to `User Settings Page`

## (optional) User Settings Page

URL: `/user/settings`

Authorization: `Registered user`

Credentials: `user`, `supervisor`, `coordinator`, `uploader`

### (optional) Change the email section:
* email field 
* `Save button` - when an email is successfully validated and unique. The `Snack` with the following information will be presented "Confirm new email by receiving it"

### (optional) Change the password section:
* password field
* confirm password field
* `Save button` - if passwords contain at least 8 characters and are the same the `Snack` will appear with the information "Password successfully changed`

### (optional) Change the username section:
* `username` field
* `Save button` - if the username is proper and has a unique name it will be changed and `Snack` will be shown with the information "Username properly changed"

## (optional) Email Changed Page

Redirect from an email

URL: `/email-changed` + `token` and `email`

Authorization: `Everyone`

Credentials: `Not required`

* this page will send `token` and `email` by GET method and will confirm new email
* token will expire after few hours


