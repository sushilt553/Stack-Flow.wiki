Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * switch component goes over here
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `SplashPage`

* `/home`
  * `Home`

* `/search/:tags`
  * `Search`

* /login
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/questions`
  * `QuestionIndex`
    * `QuestionIndexItem`

* `/questions/new`
  * `QuestionForm`

* `/questions/:question_id`
  * `QuestionShow`
    * `QuestionForm`
    * `AnswerShow`
    * `AnswerForm`

* `/tags`
  * `TagIndex`

* `/tags/:tagId`
  * `TagShow`

* `/search/:tags`
  * `Search`
