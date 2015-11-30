## Installation commands

To create a Cloud9 workspace to run LocalSupport:

1. Fork the http://github.com/AgileVentures/LocalSupport repo (fork button at top right of github web interface)
1. Create a workspace in Cloud9. Fill in the fields:
    - **Workspace name:** LocalSupport (or anything else that fits you)
    - **Clone from Git or Mercurial URL:** the url of your forked repository, e.g. `https://github.com/your-git-id/LocalSupport.git`
    - **Choose a template:** Seclect the Rails / ruby icon
    - Click the *Create workspace* button

1. Make sure that the Gemfile refers to a Cloud9 preinstalled ruby. To learn the preinstalled versions, type in the terminal window :`$ rvm list`. Edit the Gemfile to refer to one of the listed versions (see why in the next section).
    - For instance, the current ruby version is ruby-2.2.1. The Gemfile version is '2.0.0' and must be change to ruby '2.2.1'
1. Install Qt webkit: 

    `$ sudo apt-get install libqtwebkit-dev`
1. Install postgreSQL. If the version is not 9.3, the sed command needs to be edited.

    - `$ sudo apt-get install -y postgresql`
    - `$ sudo sed -i 's/local[ ]*all[ ]*postgres[ ]*peer/local all postgres peer map=basic/' /etc/postgresql/9.3/main/pg_hba.conf`
    - `$ sudo sed -i "$ a\basic $USER postgres" /etc/postgresql/9.3/main/pg_ident.conf`
    - `$ sudo /etc/init.d/postgresql restart`
    - Edit config/database.yml to add `template: template0` to development configuration, to get rid of a character set error
1. Install X virtual frame buffer

    `$ sudo apt-get install xvfb`
1. `$ git checkout develop`
1. Run `$ bundle install` to get the gems
1. Run `$ selenium install` to download jars that this gem needs
1. Run `$ bower install` to get the javascript dependencies
1. Update the heroku tools (optional): `$ wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
1. Run the following to get the database set up and import seed data

    ```ruby
    bundle exec rake db:create
    bundle exec rake db:migrate
    bundle exec rake db:categories                                          
    bundle exec rake db:seed
    bundle exec rake db:cat_org_import
    bundle exec rake db:pages
    bundle exec rake db:import:emails[db/emails.csv]
    bundle exec rake db:migrate RAILS_ENV=test  
    ```
1. Run locally with `rails s -b $IP -p $PORT` (in either a terminal or *run configuretion* window)
1. Run the test (note the explicit call to xvfb when executing cucumber -- Cloud9 does not run with a X-server)

    ```ruby
    bundle exec rake spec
    xvfb-run -a bundle exec rake cucumber
    ```

## Pending questions

At the time of this writing, all spec tests pass and only one cucumber scenario fails. But there are numerous deprecation warnings, and I don't know if they are related to Cloud9 or to the ruby version.

- What is the impact of changing the ruby version to accomodate Cloud9?
- What is the impact of modifying the database.yml file and why do I get an error message about UTF-8 and Unicode if this change is not made?


## Why use a preinstalled versions of ruby on Cloud9

Last week, I wrote that I hit the 1GB disk quote limit of the free Cloud9 account while installing LocalSupport. I dug into that that and learned the following:

- Cloud9 provides a 1GB virtual filesystem (dubbed 'none' in df output) for the user's data in which all the preinstalled software is represented as links into a shared filesystem. The user's data filesyste appears almost empty when a new workspace is created.
- When I installed LocalSupport last week, I installed the version 2.0.0 of ruby to comply with the Gemfile, sinece the ruby preinstalled versions in Cloud9 are: ruby-1.9.3-p551, ruby-2.1.5, ruby-2.2.1, and I ended with the virtual filesystem nearly full before the 'create database' step. 
```
c9905557:~/workspace $ df -BM
Filesystem               1M-blocks    Used Available Use% Mounted on
none                         1113M   1024M       14M  99% /
tmpfs                       26170M      0M    26170M   0% /dev
shm                            64M      0M       64M   0% /dev/shm
tmpfs                       26170M      0M    26170M   0% /sys/fs/cgroup
/dev/mapper/volg1-lvdata   957405M 584426M   324324M  65% /nix
/dev/mapper/volg1-lvdata   957405M 584426M   324324M  65% /etc/hosts
tmpfs                       26170M      0M    26170M   0% /proc/kcore
tmpfs                       26170M      0M    26170M   0% /proc/timer_stats
```
- Note thet the ruby installation alone consumed almost half of my virtual disk.
- I then tried to install with the preinstalled version 2.2.1. I had to adjust 2 files (Gemfile and database.yml). The resulting filesystems usage is:

```
c9905557:~/workspace (develop) $ df -BM
Filesystem               1M-blocks    Used Available Use% Mounted on
none                         1113M    690M      349M  67% /
tmpfs                       26170M      0M    26170M   0% /dev
shm                            64M      0M       64M   0% /dev/shm
tmpfs                       26170M      0M    26170M   0% /sys/fs/cgroup
/dev/mapper/volg1-lvdata   957405M 581728M   327021M  65% /nix
/dev/mapper/volg1-lvdata   957405M 581728M   327021M  65% /etc/hosts
tmpfs                       26170M      0M    26170M   0% /proc/kcore
tmpfs                       26170M      0M    26170M   0% /proc/timer_stats
```

- LocalSupport is running locally, as far as I can see (which is not very far). All spec tests passed. For cucumber, 1 scenarios failed end 249 passed.

In conclusion, to run LocalSupport in Cloud9 free plan if it must be compatible with the preinstalled version.
