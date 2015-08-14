Thanks for offering your skills to alliance. Here are the instructions you will need to get started with working on alliance locally on your machine.

alliance is a Rails 4.1 web app with an Angular/Pure CSS frontend and a Postgres 9.4 database. It's powered by Twilio (text messaging) and Sendgrid (email). It can be easily hosted on Heroku or a bare server. 

Please look over the Issues for the project for a good place to start or feel free to submit a pull request with a feature you would like to see implemented. 

First, clone the repo locally

https://github.com/Brit200313/alliance

    $ git pull origin master
    $ bundle install 
    $ rake db:create
    $ rake db:migrate
Checkout a new feature branch

    $ git checkout -b my-new-feature
Make your code changes (commit early and often)

    $ git status
    $ git add <your files>
    $ git commit -m 'helpful commit explanation' 
    $ git push 

When the feature is complete, submit a pull request from the feature branch of the repo to Master. Please include lots of information and a link to the issue you could be looking to solve. 

Please keep an eye on whether your pull request is accepted. Reviewers will leave comments on the PR if additional changes need to be made before it is accepted.

Thanks for your help!