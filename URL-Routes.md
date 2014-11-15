# Django Endpoints

    /
    /about
    /documentation
    /signup
    /login
    /editor (serves up an Ember SPA)
    /api/.*

# Ember Endpoints

Lists all of the users' procedures (default view).

    /editor/#/procedures   

This opens up the actual builder for procedure 42 (actual value should be a SHA string of procedure id for security).

    /editor/#/procedures/42

A simple page that allows the user to update email/password

    /editor/#/account