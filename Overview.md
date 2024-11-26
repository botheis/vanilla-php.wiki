Vanilla-php is a lightweight MVC php framework. It means it has less behaviors than big frameworks such as Symfony or Laravel. So what can we expect from framework as small as Vanilla-php ?

# Overview of what this framework can do

## This Framework can use customized routes:
The routes can
* Requests can be filtered on the method used for the request
* URIs rewriting hiding variables names : use path style uris
* URIs handle mandatory parameters
* URIs handle optional parameters
* Routes handle Middlewares
* Launch personalized callable on matching routes

## The workflow can be altered thanks to Middlewares
The middlewares gives to the developer the opportunity to launch tests before the page execution and ensure initials conditions are validated.

## Generate (simple) sql request for you
The model gives the dev the possibility to query the database, without directly forging the request.

## We can create structured Views tree

- We have the possibility to render views
- To render partial views inside views
- Use metadatas to performs some replacements:
  - &csrf : add a input hidden containing csrf information.
  - &render(view.name) to simplify the importation of partial views
  - &pagination to allow the user to have some mimimal pagination items displayed on the page
  - &data(path.to.key) allows access to the databag.