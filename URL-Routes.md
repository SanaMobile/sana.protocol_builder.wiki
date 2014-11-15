Django will serve the following endpoints

    /
    /about
    /documentation
    /signup
    /login
    /editor
    /api/.*

These URLs are all served by Ember from the `/editor` end point

    /editor/#/procedures     (listing all of the users' procedures) [default view]
    /editor/#/procedures/42  (brings up the actual builder)
    /editor/#/account        (allows user to update email/password)