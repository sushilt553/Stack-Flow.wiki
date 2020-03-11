## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:id` -change user info

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `questions`
* `GET /api/questions` - returns questions
* `GET /api/questions/:id` - returns a question
* `POST /api/questions` - creates a question
* `PATCH /api/questions/:id` - edit a question
* `DELETE /api/questions/:id` - delete a question

### `answers`
* `GET /api/answers` - returns answers
* `POST /api/:question_id/answers` - create an answer
* `PATCH /api/answers/:id` - edit an answer
* `DELETE /api/answers/:id` - delete an answer

### `votes`
* `POST /api/questions/:question_id/votes` - upvote/downvote a question
* `POST /api/answers/:answer_id/votes` - upvote/downvote an answer

### `search`
* `GET /api/search` - filter questions by tags searched.

### `tags`
* `GET /api/tags` - returns all tags.
* `GET /api/tags/:id` - returns a tag with associated questions.
