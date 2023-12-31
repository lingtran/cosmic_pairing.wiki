# Getting Started - Iteration 0
## Tutorials 
### Create project scaffold with client and server separations
Worked through the tutorial for ['Developing a Single Page App with Flask and Vue.js'](https://testdriven.io/blog/developing-a-single-page-app-with-flask-and-vuejs/)
### Intro to graph database concepts
Walked through tutorials to get introduced to Neo4j concepts related to graph databases on [this page](https://neo4j.com/developer/graph-database/)
### Translate RDMS to graph
1. Read Neo4j documentation guide for translating relational DB models to graph on [this page](https://neo4j.com/developer/relational-to-graph-modeling/)
2. Referenced diagram of relational entities to draft graph model for api
### Setup api with Neo4j Sandbox 
1. Created a sandbox at [https://sandbox.neo4j.com/](https://sandbox.neo4j.com/) and grabbed required credentials
2. Set up a 'hello world' database and query in server app

Worked through documentation for ['Getting Started with Neo4j and Flask'](https://neo4j.com/developer/python-movie-app/)

# Introduce test and initial endpoints

Continue to reference documentation for ['Getting Started with Neo4j and Flask'](https://neo4j.com/developer/python-movie-app/)

## Pivot database strategy
_February 26, 2022_ - Reflected that maybe appetite for learning is greater than time in a day needed deliver for self at this time. Wanting to learn a new domain (astrology), get better in Python/Flask, AND different type of database (graph db) may be too much all at once. So for the time being, pivoting to get MVP up and running with a RDMS (Postgres). Then re-assess need/desire/find use case to incorporate a NoSQL db. This will help minimize some getting started overhead. Kudos for exploring and doing the tutorials! 🌺

## Introducing PostgreSQL database in Flask app
Referenced for setup DigitalOcean post ['How to use a PostgreSQL Database in a Flask Application'](https://www.digitalocean.com/community/tutorials/how-to-use-a-postgresql-database-in-a-flask-application)

## Pivot front-end strategy
_December 2022_ - Continue reflection that appetite for learning remains still larger than time allows. So rather than learning a super new framework, decided to pivot to React with Typescript, a front-end framework that I'm familiar enough with to get up to speed more quickly, but new enough to still be interesting. ([Setup resource here](https://create-react-app.dev/docs/getting-started/)) An additional setup made pertained to putting accessibility first. [Opted in to make a progressive web app](https://create-react-app.dev/docs/making-a-progressive-web-app/) and use [Joy UI](https://mui.com/joy-ui/getting-started/overview)(components library).

* Did not create app with PWA template. Had to migrate. Referenced [this tutorial](https://engineering.99x.io/converting-react-app-into-a-pwa-43a247c35886).

## Pivot back-end strategy
_August 2023_ - Pivot to Rails backend to get reacquainted with framework given day job uses it. Want to level up and deepen understanding of it.
* [Rails guide](https://guides.rubyonrails.org/v5.0/getting_started.html)
  * [Rails API-only](https://guides.rubyonrails.org/api_app.html)
* Considering this: `react-rails` gem [github](https://github.com/reactjs/react-rails#get-started-with-shakapacker)
* Considering [this Rails backend/React frontend approach](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend)