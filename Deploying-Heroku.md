This page details the process we took to deploy Kindred using Heroku. It follows the steps we took in response to this [GitHub Issue](https://github.com/NikitaDouglas/acebook-Kindred/issues/2). 

We worked through the [Getting Started on Heroku with Rails 6.x](https://devcenter.heroku.com/articles/getting-started-with-rails6) guide; we were updating an existing Rails app, and many of the necessary setup steps had already been completed in the repo that we forked to begin the project. 

We ran into an error when trying to open our app in the browser using the `heroku open` command; this was the error message: 

[INSERT HEROKU_ERROR_IMAGE]

We used the `heroku logs` command to view our logs and try to ascertain what went wrong - we saw this entry in our logs: **ActionController::RoutingError (No route matches [GET] “/about”)**

https://stackoverflow.com/questions/14593538/make-heroku-run-non-master-git-branch
https://stackoverflow.com/questions/21947406/git-push-heroku-master-says-everything-up-to-date-but-the-app-is-not-current

Things we learnt:

- Heroku will only ever open the Master branch
- When you git push Heroku master it will only push your master branch you have to specify a local one if that's what you want to use"


