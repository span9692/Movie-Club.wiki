### This is where we will lay out the process we take to complete this project, chronologically

> Step one was where we began project planning
>> - We spent a few days laying out what we thought the entire project should look like

> Step two was user authentication and authorization
>> - We instantiated a system where a user could register an account, then log in and out at their leisure
>> - We then instantiated restore user functionality, allowing the users login state to be preserved after navigating away from the website
>> - A requireAuth function was created to check if a user is authorized
>> - The pug files for user registration and login were created, along with the layout, index and error pug files

> Step three was setting up our `CSRF` protection for our form submissions and our `asyncHandler` for our error handling
>> - We knew we were going to have several different pages with a number of different forms, so we created a `utilities folder` to hold `CSRF` and our `asyncHandler` and exported accordingly

> Step four was creating the database to hold our data, migrating, then seeding said data
>> - We created a list of 25 popular movies to allow the user to navigate through
>> - We created a demo user for testing purposes. 
>> - We created pug files for our full `movie list`, `watchlist`, `individual movie` and `movie edit` pages.


***

> > > ## This is when we set up our heroku server

***


> Step five was front end routes
>> - We created all the routes and functionality for movie and watchlist manipulation
>> - We edited the routes for `user login`, `user logout` and `user registration` to be properly functional

> Step six was creating our API routes
>> - We succeeded in making our `Like/dislike` button update correctly without reloading the page, via a fetch request
>> - We also succeeded in making our button to remove a movie from the watchlist not need to refresh to update the page to exclude the appropriate movie

> Step seven was testing
>> - We went through all of our pages and tested the functionality our several times to ensure completion.

> Step eight was refactoring and regulation
>> - We went back through and added functionality to allow logged in users access to more parts of the application than non logged in users
>> - We improved navigation
>> - We improved the flow of the pages and how they could access each other

> Step nine was css styling
>> - We spent a bit of time coming up with a color scheme that we liked and that fit in with Halloween.
>> - We added images to the movie pages and to the landing page to liven up the project
>> - We ensured all pages conformed to the same layouts and flow