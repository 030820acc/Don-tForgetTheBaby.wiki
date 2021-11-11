# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Adding / Deleting Tasks

* Users can add a task without causing a refresh.
    * `POST /api/tasks/new`

* Users can delete a task without causing a refresh.
    * `DELETE /api/tasks/:id`
