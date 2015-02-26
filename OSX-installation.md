Notes on OSX installation

capybara-webkit gem
-------------------
_NOTE TO SAM: I found this text on the previous installation notes. Maybe it needs additional highlighting?_ Note that on Mac, even after performing the aforementioned install, you are likely to need to install something else to get the qmake build tool. Install Homebrew, if you don't have it already, then run brew install qt. Then you should be able to run gem install capybara-webkit -v '1.0.0' successfully. If you do have homebrew, run the following: 

```
brew update
```

```
brew install qt
```
After that try running bundle install again.

Installing database
--------------------- 

Type the following onto command line:
```
psql
```
Then you should see this:
```
psql (9.3.4)
Type "help" for help.

username=# 
```
username will be your name. Next to that type the following: 
```
ALTER ROLE "postgres" WITH CREATEDB;
```
You should then be able to go through the following steps: 

```
bundle exec rake db:create
bundle exec rake db:migrate
bundle exec rake db:categories
bundle exec rake db:seed
bundle exec rake db:cat_org_import
bundle exec rake db:pages
bundle exec rake db:import:emails[db/emails.csv]
```