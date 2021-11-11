# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Adding / Modifying / Deleting Tasks

* Users can add a task without causing a refresh.
    * `POST /api/tasks/new`

* Users can edit a task without causing a refresh.
    * `PUT /api/tasks/:id/edit`

* Users can delete a task without causing a refresh.
    * `DELETE /api/tasks/:id`
