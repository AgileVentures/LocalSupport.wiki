## From Rails 3.1 to 3.2

You need to upgrade Ruby to version 1.9.3 to get the rake cucumber task to work. You need to do this anyway
to match the ruby deployed by Heroku. [rvm](http://rvm.io) works, but you could also try [rbenv](https://github.com/sstephenson/rbenv) which is recommended by the Rails team.

Rails 3.2 is now merged into tansaku/master . To upgrade your copy, `git pull upstream master` then run `bundle install`.
You may also need to run `bundle exec rake db:migrate` and `bundle exec rake db:categories` if your database isn't up to date.  See also [[Installation]] for the latest seeding commands.

### What we changed

We ran `bundle update` after upgrading Rails in the Gemfile, which upgraded versions in `Gemfile.lock`. Then we checked `Gemfile.lock` into git. You can see our changes in [pull request #80](https://github.com/tansaku/LocalSupport/pull/80/files)

### Deprecation warnings while testing

Sam fixed these warnings in upstream/master, in [commit ab993f](https://github.com/tansaku/LocalSupport/commit/ab993f9e5e10f47637676ef38738ebb964f7a5ad)

Travis logged these warnings in [Build 275](https://travis-ci.org/tansaku/LocalSupport/builds/9474191)
```
DEPRECATION WARNING: Calling set_table_name is deprecated. Please 
use `self.table_name = 'the_name'`    instead. (called from <class:CategoryOrganization> at 
/home/travis/build/tansaku/LocalSupport/app/models/category_organization.rb:2)
```
[app/models/category_organization.rb](https://github.com/dcorking/LocalSupport/blob/e23d99cb201d947490c22560065494f0802a4f83/app/models/category_organization.rb)

RSpec `stub!` is deprecated - use `stub`

RSpec `mock` is deprecated - use `double`

### twitter-bootstrap

We made small changes to the font-awesome code in [`app/assets/stylesheets/bootstrap_and_overrides.css.less`](https://github.com/dcorking/LocalSupport/blob/e23d99cb201d947490c22560065494f0802a4f83/app/assets/stylesheets/bootstrap_and_overrides.css.less) to suit the upgrade from version 2.2.6 to 2.2.7 of the twitter-bootstrap-rails gem.

### Cucumber / Minitest crash

Weird crash in minitest when running cucumber in Travis. See line 903 of [Build275](https://travis-ci.org/tansaku/LocalSupport/builds/9474191). We fixed it by upgrading the Ruby version in .travis.yml from 1.9.2 to 1.9.3. 

### vendor/plugins deprecation warnings while deploying to Heroku

`vendor/plugins` is deprecated in Rails 3.2, and does not work in Rails 4.

LocalSupport doesn't use vendor plugins but Heroku does, in Rails 3. 
* https://gist.github.com/mtc2013/6079095

When we upgraded to Rails 4.0, Heroku dealt automatically with the deprecations

* http://stackoverflow.com/a/9042604

* https://devcenter.heroku.com/articles/rails4#upgrading-a-rails3-app

## From 3.2 to 4.0

Run `bundle install` after checking out a Rails 4.0 version of LocalSupport.

You may also need to run `bundle exec rake db:migrate` and `bundle exec rake db:categories` if your database isn't up to date.

**Development branch** [mtc2013:rails40](https://github.com/mtc2013/LocalSupport/tree/rails40)

As we did when upgrading to 3.2, we ran `bundle update` after upgrading Rails in the Gemfile, which upgraded versions in `Gemfile.lock`. We then checked `Gemfile.lock` into git.

### Gmaps blank on first display

* https://github.com/apneadiving/Google-Maps-for-Rails/issues/357

Sometimes, the Google Map does not render on first visit to the home page. Some errors show in the browser javascript console. How can we make this failure repeatable?

> [7:59:38 PM] Michael: maybe theres a javascript error
> [8:02:53 PM] Michael: Uncaught ReferenceError: Gmaps is not defined
> [8:03:00 PM] Michael: Uncaught Error: Sprockets::FileNotFound: couldn't find file 'twitter/bootstrap'
>   (in [/app/app/assets/javascripts/application.js](https://github.com/mtc2013/LocalSupport/blob/5006f58c16bd34b4f07e8d5863fcf528b0a3a833/app/assets/javascripts/application.js):9)

There is some progress on Issue 357 above, including these links to possible workarounds:
* http://stackoverflow.com/questions/13807686/gmaps4rails-and-turbolinks-not-loading-without-full-page-refresh/13825286#13825286
* https://github.com/apneadiving/Google-Maps-for-Rails/pull/328

Until we make time to test the workarounds, or see a fix, we are treating this as a blocker.

(Read background info on Turbolinks in [a Rails Guide](http://guides.rubyonrails.org/working_with_javascript_in_rails.html#turbolinks).)

### HTTP verb constraint

* http://guides.rubyonrails.org/routing.html#http-verb-constraints

### Mass assignment protection

protected_attributes gem or strong parameters protection model?  (gem not supported after 4.0)

* http://weblog.rubyonrails.org/2012/3/21/strong-parameters/
* http://edgeapi.rubyonrails.org/classes/ActionController/StrongParameters.html

### Weird minitest crash returns

We haven't seen it in LocalSupport yet, but according to several threads elsewhere on github, the weird minitest crash is back again in Rails 4.  It seems to be a `cucumber-rails` issue, and is not a blocker as it can probably be worked around. Nevertheless, this pull request is under review at cucumber-rails: 

* #256 [(dumb) Fix for Rails4](https://github.com/cucumber/cucumber-rails/pull/256)
    * cross-linked to these open cucumber-rails issues:
        * #252 [`bundle exec rake` runs minitest with cucumber options and raises exception](https://github.com/cucumber/cucumber-rails/issues/252)
        * #253 [`rake cucumber` fails on new rails 4 project with both rspec and cucumber](https://github.com/cucumber/cucumber-rails/issues/253)
    * and this open cucumber/multi-test pull request
        * #2 [Disables Minitest when someone tries to explicitly enable autorun](https://github.com/cucumber/multi_test/pull/2)