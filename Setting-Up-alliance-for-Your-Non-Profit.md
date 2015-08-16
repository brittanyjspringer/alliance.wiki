Note: Deploying alliance is incredibly easy if you are familiar with [Heroku](www.heroku.com). If you are not familiar with Heroku, get started [here](https://devcenter.heroku.com/articles/getting-started-with-ruby#introduction).

Before getting started, your organization will need a [Heroku](www.heroku.com) account, [Twilio for Non-Profits](www.twilio.org) account and a [Sendgrid](www.sendgrid.com) account. Don't worry, these will be free. 

Once you have those environment variables, click the **Deploy** button below:

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/Brit200313/alliance)

Choose a **name** for your app (your-non-profit-name-alliance has a nice ring to it). Once your copy of alliance is successfully deployed, on the [Heroku](www.heroku.com) dashboard, click on your new app, select **Settings** and then **Reveal Config Vars**. 

Enter in the following keys and their values: 

* TWILIO_ACCT_SID
* TWILIO_AUTH_TOKEN
* TWILIO_PHONE_NUMBER
* SENDGRID_USERNAME
* SENDGRID_PASSWORD
* ADMIN_EMAIL
* ADMIN_PASSWORD

and save. 

You now have a running copy of alliance. You can access your app at name.herokuapp.com.
***
Continue getting setup by signing in to the app with the admin credentials, navigating to **/admin**, clicking on **Users** and adding in your coaches. 



