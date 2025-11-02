# Ruby on Rails and React.js project setup guide
## Creating the Rails application
1. for a very basic Rails API run `rails new your_project --api --minimal -d postgresql`
2. run `rails db:create db:migrate`
3. In `Gemfile` uncomment `gem "rack-cors"` then run `bundle install`
4. In `/config/initializers/cors.rb` uncomment the code and replace `origins "example.com"` with `origins 'localhost:5173', '127.0.0.1:5173'`
5. run `rails s`

## Creating the React.js app
2. `cd` into your rails project directory and run `mkdir front_end`
3. run `cd front_end` and then run `yarn create vite`
4. Add your project name, select `React` as your framework, select `JavaScript` as your variant.
5. follow the guide to setup tailwind [here](https://tailwindcss.com/docs/installation/using-vite)
