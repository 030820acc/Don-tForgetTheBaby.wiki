# User-facing Routes

## Log-in / Splash-page

This page displays a log-in form.

* `Get /login`
* `Post /login`

## Sign-up

This page displays a sign-up form.

* `Get /sign-up`
* `Post /sign-up`

## Dashboard

This page displays a combined list of all tasks a user has. The user can also go into individual lists, listed on the left sidebar, to sort tasks by a specific list.

* `Get /:username`