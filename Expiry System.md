# Expiry System
Deals with expiry/archival of urls


## Schedular based 
some schedular can be placed at the middleware or database server itself which keeps a timer for each ```to be expired``` urls and runs expiry procedure.
This system has a lot of memory overhead since storing timer requires space and will grow on order of n.

## Trigger based
A trigger can be placed while creating new urls and redirecting urls this trigger will check that particular url and will run expiry procedure if expiry is reached. This sort of system will make url redirection and creation slow.