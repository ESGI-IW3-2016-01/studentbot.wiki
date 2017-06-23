# How to add a new API #

## PHP Classes ##

## Key ##

Edit `parameters.yml.dist` and add a new line for each public and secret key you need.

    my_api_key : "%env(MY_API_KEY)%"

Then, on Heroku Dashboard, go to `Config variables` and add a new line

    MY_API_KEY 1234556798098765431234567890




