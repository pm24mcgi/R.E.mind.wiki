<h1 align="center">:Welcome to R.E.mind!</h1>
<h1 align="center">:house_with_garden::earth_americas::briefcase::office:</h1>

<p align="center">The notes app for Real Estate professionals to keep track of the properties they engage with.
We can all be a little forgetful at times. Remind yourself of the important Real Estate details with R.E.mind!</p>

<p align="center"><a  href="https://r-e-mind.herokuapp.com/">R.E.mind Live Demo</a></p>

# Getting started
1. Clone this repository
```
git clone https://github.com/jabistro/survivr
```
2. Install dependencies
```
npm install
```
3. Create a .env file based on the example with proper settings for your development environment
4. Setup your PostgreSQL user, password and database and make sure it matches your .env file
5. Migrate and seed your database
```
npx dotenv sequelize db:create
npx dotenv sequelize db:migrate
npx dotenv sequelize db:seed:all
```
6. Run `npm start` in folder "backend", then run `npm start` in folder "frontend"
7. Get to surfing!


# Application Architecture
R.E.mind is built on a React/Redux frontend and an Express backend, while using PostgresSQL as a database.

# Techonologies Used
* [React.js](https://reactjs.org/)
* [Redux](https://redux.js.org/)
* [Javascript](https://www.javascript.com/)
* [PostgresSQL](https://www.postgresql.org/)
* [Sequelize](https://sequelize.org/)
* [Express.js](https://expressjs.com/)
* [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)

# Conclusion and Next Steps
The next step for R.E.mind is to broaden the functionality of comments, likes, and tags.

# Contact
<a href="https://www.linkedin.com/in/john-allan-hinds-2aba11237/">Linkedin</a> | <a href="https://github.com/jabistro">Github</a> |
<a href="https://github.com/jabistro/survivr/wiki">Git Wiki for R.E.mind</a>

# Feature List

R.E.mind is a full stack application that allows users to create and track properties they are currently or plan to engage with. Bonus features are currently under development.

## 1. New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Logged in users are directed to their profile page which displays their tasks.
* Logged out users are directed to the home page.

## 2. Hosting on Heroku

## 3. Properties (Notebooks)
* Logged in users can POST properties.
* Logged in users can EDIT and DELETE properties.
* Logged in users can GET all their properties.

## 4. Notes
* Logged in users can POST their notes to properties.
* Logged in users can EDIT and DELETE their own notes.
* Logged in users can GET all their notes by each property.

## 5. Production README
* Brief explanation of what the app is and does.
* How to start development environment
* Technologies used
* Link to live site
* Link to Wiki docs
* Discussion of two features that show off the team's technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## 6. Bonus Features
* Rich-Text Editing
* Google Maps API
* Tasks
* Lists
* Calendar
* Search
* Tags

# DB Schema
![170887783-e8d9b2f6-fd17-4904-b295-e62db8b984fd](https://user-images.githubusercontent.com/99216796/172063314-dc8712c5-5fde-4c6b-9d6c-785b36b3ecae.png)

