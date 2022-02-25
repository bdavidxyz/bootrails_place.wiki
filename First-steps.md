## 1. Create a .env file at the root of the project

It will be ignored by git, but will be useful locally.

Add one key: APP_EMAIL_FROM=from@example.com

## 2. Carefully read the README.md file

There are all prerequisites and instructions to run Bootrails locally, to launch tests, and deploy your app to production.

## 3. Run the test suite locally, ensure everything is working on your machine

```
yarn test
bin/rails test
bin/rails cypress:run
```

## 3. (Optional) Rename the project.

If you don't want your project to be named "Bootrails", you can

 - rename the top folder,
 - rename the module under config/application.rb
 - do a find all/replace all for all the remaining occurences (warning ! case is sensitive).

## 4. Launch the visual test suite to understand all what Bootrails can do

```
bin/rails cypress:open
```

And click on the top-right button to launch all tests.

Now you have a good overview of Bootrails capacities.




