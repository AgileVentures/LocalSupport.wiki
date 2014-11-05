## Interesting question is about when is it effective to automate?

Seems like we could have a version of the site which was just the fusion tables backed map, and a google form that was linked up so people could request updates to their addresses, contact details etc.  The real question is what is the volume of requests ever likely to be?

If there are only ever going to be one or two a week, then manual update would be fine, and actually maybe we want to have human contact when people update their details, i.e. you might well want to have a chat with an organisation that is moving or has undergone some changes ...

## Red-Green-Refactor

Is this the real sequence? 

* Red cucumber
* Red rspec
* Green rspec
* Refactor underlying code
* Refactor rspec
* Green cucumber
* Refactor underlying code
* Refactor rspec
* Refactor cucumber

## Test scripts

We frequently use Capybara's [`has_xpath`](https://github.com/jnicklas/capybara/blob/master/lib/capybara/node/matchers.rb#L132) method in our view specs and cucumber steps.  This XPath cheatsheet from Microsoft has been useful:

* [MSDN XPath Examples](http://msdn.microsoft.com/en-us/library/ms256086.aspx)