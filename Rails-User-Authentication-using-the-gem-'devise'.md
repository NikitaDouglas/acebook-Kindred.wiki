This page lists the actions we took to install and use the gem 'devise' to automate user authentication in our Kindred Acebook user sign up process.

For the official devise documentation [click here](https://github.com/heartcombo/devise)

## Learnt:

When a user hasn't signed up and visits the index of the application:

- if they visit another URL, they are redirected to the index
- they can see a sign up page which prompts them to enter in their email address and password. 
- they can only enter valid emails, otherwise they see helpful information to indicate why the email was not valid
- they can only enter passwords between 6-10 characters, otherwise they see helpful information to indicate why the password was not valid
- When they submit their details, they are logged in and redirected to their posts page with a message saying they were successful signing up

## Setting up devise gem:

1. Visit the [getting started](https://github.com/heartcombo/devise#getting-started) section of documentation and follow steps to bundle install gem. When you see the following stop and do as follows:
```
 - *Follow steps and then will see the below in terminal:*

 1.  Ensure you have defined default url options in your environments files. Here
     is an example of default_url_options appropriate for a development environment
     in config/environments/development.rb:

       config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }

     In production, :host should be set to the actual host of your application.

     * Required for all applications. *

 2. Ensure you have defined root_url to *something* in your config/routes.rb.
     For example:

       root to: "home#index"
     
     * Not required for API-only Applications *

 3. Ensure you have flash messages in app/views/layouts/application.html.erb.
     For example:

       <p class="notice"><%= notice %></p>
       <p class="alert"><%= alert %></p>

     * Not required for API-only Applications *

 4. You can copy Devise views (for customization) to your app by running:

       rails g devise:views
```

### Still to close out:
- production env, :host port integration with heroku 
- interaction with travis
- test database/env


