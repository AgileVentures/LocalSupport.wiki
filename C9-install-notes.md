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

- LocalSupport is running locally, as far as I can see (which is not very far). All spec tests passed. For cucumber, 25 scenarios failed end 220 passed.

In conclusion, it would be possible to run LocalSupport in Cloud9 free plan if it was compatible with the preinstalled version.

## Commands

These are the commands thet were used to create the workspace:

- `$ rvm list` 
    - Shows that current ruby version is ruby-2.2.1. Edit the Gemfile to change from ruby '2.0.0' to ruby '2.2.1'
- `$ sudo apt-get install libqtwebkit-dev`
- `$ sudo apt-get install -y postgresql`
- `$ sudo sed -i 's/local[ ]*all[ ]*postgres[ ]*peer/local all postgres peer map=basic/' /etc/postgresql/9.3/main/pg_hba.conf`
- `$ sudo sed -i "$ a\basic $USER postgres" /etc/postgresql/9.3/main/pg_ident.conf`
- `$ sudo /etc/init.d/postgresql restart`
    - Edit config/database.yml to add "  template: template0" to development configuration, to get rid of a character set error
- `$ sudo apt-get install xvfb`
- `$ git checkout develop`
- `$ bundle install`
- `$ selenium install`
- `$ bower install`
- `$ wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
- `$ bundle exec rake db:create`
- `$ bundle exec rake db:migrate`
- `$ bundle exec rake db:categories`                                          
- `$ bundle exec rake db:seed`
- `$ undle exec rake db:cat_org_import`
- `$ bundle exec rake db:pages`
- `$ bundle exec rake db:import:emails[db/emails.csv]`
- `$ bundle exec rake db:migrate RAILS_ENV=test`                          
- `$ bundle exec rake spec`
- `$ bundle exec rake cucumber`

## About logs

For more informations, lokk at the log files:

- `install.log`: the details of the installation
- `spec.log`: the full output from spec from `bundle exec rake spec > spec.log 2>&1`
- `cucumber.log`: the full output from cucumber from `bundle exec rake cucumber > cucumber.log 2>&1`