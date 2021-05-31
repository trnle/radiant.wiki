# User-Facing Routes

## `/`
When a user is not logged in, this page displays the splash page with navigation to log in and sign up. When a user is logged in, this page displays the users routines.
* `GET /`

## `/login`
This page displays a login form
* `GET /login`
* `POST /login`

## `/logout`
* `POST /logout`

## `/signup`
This page displays a sign up form.
* `GET /signup`
* `POST /signup`

## `/journal`
This page displays the user's care journal with all the user's routine entries that can be created, edited, or deleted.
* `GET /users/:id/journal`
* `POST /users/:id/journal`
* `POST /users/:id/journal/edit`
* `POST /users/:id/journal/delete`

## `/products`
This page displays a specific product that can be edited or deleted if custom made.
* `GET /products/product_name`
* `POST /products/product_name/edit`
* `POST /products/product_name/delete`

## `/routines`
This page displays a routine where the user can check off which products they have used that day.
* `GET /routines/:id`
* `POST /routines/:id`
