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

This opens up the actual builder for a specific procedure (actual value should be a salted SHA string of procedure id for security).

    /editor/#/procedures/{procedure_id}
    /editor/#/procedures/{procedure_id}/{page_id}
    /editor/#/procedures/{procedure_id}/{page_id}/{element_id}

A simple page that allows the user to update email/password

    /editor/#/account
    /editor/#/account/save
    /editor/#/account/delete