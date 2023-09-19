### This project establishes the API backend of an app that imitates Meetup.

The stack: 
* **Application**: Javascript, using the [Express](https://expressjs.com/) framework and the [Sequelize](https://sequelize.org/) [ORM](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping). 
* **Database**: [PostgreSQL](https://www.postgresql.org/) deployed; [SQLite](https://www.sqlite.org/index.html) for local development
* **Host**: [Render](https://render.com/)

This project employs a [RESTful](https://en.wikipedia.org/wiki/REST) approach to create a JSON API server.

Lessons are learned through hardship. One of the main lessons learned during this project is that Sequelize works well with SQLite, but struggles with PostgreSQL when the data model has any complexity. 

When:
  * the data model contains polymorphism (here, both Groups and Events both have Images), or
  * the data model uses aliases in the representation of many-to-many associations, 
Sequelize cannot construct, for eager-loading queries, valid ANSI SQL. Thus queries must be written lazy-loading, which, being inefficient, poorly scales.

This limits the utility of Sequelize for projects with any data model where the model is not straightforward. I used Sequelize as an ORM to learn how to use an ORM. However, as someone who is quite comfortable with SQL, if I were to do this project again, I would implement all queries using raw SQL passed through `sequelize.query()`.

What I enjoyed most for this project:
  * Using built-in validations and writing custom validations for data submitted via HTTP requests.
  * Writing utility functions to make the code more [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

In this project I implemented data using cascade deletion. If I were to do it again, I would implement deletions as [soft deletes](https://en.wiktionary.org/wiki/soft_deletion), which is far friendlier for data analysts who wish to examine the data for learnings.