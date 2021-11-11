# User-facing routes

# `/login`

## Log in page
This page displays a log in form
* `GET /login`
* `POST /login`



# `/signup`

This page displays a sign in form
* `GET /signup`
* `POST /signup`




# `/`
This page displays the ten most recent book reviews and the book's average ratings, as well as a navigation bar with login/signup or logout buttons.

* `GET /`



# `/bookshelves`
This page displays the current logged in user's bookshelves. Each bookshelf displays specific books with a button to remove from bookshelf. The user can also delete an entire bookshelf.

* `DELETE /booksonbookshelves/:id`
* `DELETE /bookshelves/:id`



# `/books`
This page displays the collection of all available books on the database. The user is able to filter by genre or sort by author and book title.

* `GET /books`



# `/books/:id`
This page displays all the information about a book including: title, author, cover, description reviews and ratings. If logged in, the user can leave a review and rating. The user is able to edit or delete any existing review they have written.

* `GET /books/:id`
* `POST /books/:id/ratings`
* `POST /books/:id/reviews`
* `PUT /ratings/:id`
* `DELETE /reviews/:id`
* `PUT /reviews/:id`

