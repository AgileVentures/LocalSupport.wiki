> Having got completed frustrated trying to format this reply in both Disqus and then Slack, I have resorted to adding a wiki page on the Localsupport wiki :-]

When I was reading your [article](http://agileventures.org/articles/clarifying-business-logic-and-writing-clean-code) I had role/permissioning ringing
in my ears too, but on second thoughts I wonder whether we've managed
to conflate the workflow "how a user becomes an admin" with permissioning  ? And then there's also the transitions (what happens during state change)

I played a little with the [workflow gem](http://rubydoc.info/gems/workflow/frames) to describe the state machine.

    class User

    include Workflow
      workflow do
      state :new do
        event :email_confirmed, :transitions_to => :site_user
      end
      state :site_user do
        event :apply_org_admin :transition_to => :awaiting_org_admin_review
      end
      state :awaiting_org_admin_review do
        event :review, :transitions_to => :being_reviewed
      end
      state :being_reviewed do
        event :accept, :transitions_to => :org_admin
        event :reject, :transitions_to => :site_user
        event :banned, :transitions_to => :banned
      end
      state :org_admin
      state :banned
    end
 end

Providing,

    user = User.new
    user.site_user? # => false
    user.awaiting_org_admin_review? # => false
    user.new? # => true
    user.email_confirmed!
    user.site_user? # => true
    user.review!
    puts user.current_state # => being_reviewed
     
    user.accept! # or  user.reject! or  user.banned!



With model changes,

    class User
      def new
        puts "send confirmation email"
      end
      def email_confirmed
        puts "send welcome as site user email"
      end
      def awaiting_org_admin_review?(org='')
        # check state && org
      end
      def apply_org_admin(org= '')
        # store org somewhere for later
        puts "send email to user"
        puts "sned email to site_admin"
      end
    
      def reject
        puts "send email to the author here explaining the reason for the rejection"
      end
    end


Does looking at it like this make the tests easier ? rspec tests the
the workflow and permissioning seperately.

Cumcumber, tests the combinations of of both ?

_"As a site user when I apply for org_admin
 I should get an email telling me so"_

_"As site_admin when site_user applies for org_admin
I should get the application email"_

_As a site_user awaiting_org_admin_review I shouldn't be offered further request buttons_

...

It moves the workflow into the model, but maybe this is where it
should sit?

I don't think you have such an array of different types resources and
users to warrant using cancan at the moment, but maybe workflow.

The ultimate solution would be to be able to describe the business logic and get it agreed first in Cucumber, and then auto-magically generate the state machine and permissioning ruby code, from that.