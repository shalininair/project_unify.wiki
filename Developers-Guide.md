## Development workflow 
In order to contribute to Project Unify, you need to follow these steps:

1. Ensure you have the project up and running in your machine. If not, follow the [installation steps] (#installation)
2. Check Pivotal Tracker and press ”Start” on wherever story you want to start working on 
3. Checkout the 'develop' branch and pull from main repo to make sure you have the latest code 
4. Checkout feature branch 
5. Do some programming magic
6. Commit
7. Pull from main repo to make sure you have the latest code and resolve conflicts, if any.
8. Push to your forked repo 
9. Create Pull Request to main repo 'develop' branch
10. Update PT story with the PR#
10. Wait for code review/feedback
11. See your code being merged in 
12. Celebrate and move on to the next feature!!

## Installation

In order to get up and running with Project Unity, you need to follow these steps:
- [Set Up your development environment](#prepare-your-development-environment)
  Currently we have instructions for
    - [Pivotal Tracker](#pivotal-tracker) 
    - [c9.io](#setup-on-c9io)
    - [OSX](#setup-on-osx)
- [Use github](#github)

### Prepare your Development Environment

#### Pivotal Tracker
1. You should sign up for [agileventures.slack.com](https://agileventures.slack.com/) and in slack, access the [project_unify channel](https://agileventures.slack.com/messages/project_unify).
 
2. Request Thomas Ochman/ Sam Joseph for access to the project on Pivotal Tracker.

#### Setup on c9.io

You should have forked the repo under your own username in Git.

1. In c9.io, create a new workspace, provide your forked repo name to "Clone from Git or Mercurial URL" 

2. Select the "Custom" template and let c9 create your instance.

3. postgres is already installed in all c9 instances, but you have to configure it:
    1. `sudo sed -i 's/local[ ]*all[ ]*postgres[ ]*peer/local all postgres peer map=basic/' /etc/postgresql/9.3/main/pg_hba.conf`
    2. `sudo sed -i "$ a\basic $USER postgres" /etc/postgresql/9.3/main/pg_ident.conf`
    3. `sudo /etc/init.d/postgresql restart`
    4. Edit config/database.yml to add `template: template0` to the "default: &default" section, to get rid of a character set error

#### Setup on OSX
1. Install [RVM](https://rvm.io/).

  ```shell
  $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
  $ curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --ruby
  ```
  
  Once the installation is complete you need to load `rvm` for your current session. 

  ```shell
  $ source ~/.rvm/scripts/rvm
  ```

2. Install [Ruby 2.3.0](https://rvm.io/rubies/installing).

  ```shell
  $ rvm install 2.3.0
  ```

  Select ruby version
  
  ```shell
  $ rvm use 2.3.0
  ```

3. Install [Bundler](http://bundler.io)

  ```shell
  $ gem install bundler
  ```

4. Install [Homebrew](http://brew.sh) if you don't have it already.  

  ```shell
  $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  ```
  
  If you do have Homebrew, run `brew update`.

5. Install [postgreSQL](http://www.postgresql.org).
 
  ```shell
  $ brew install postgres
  ```
  
  To verify the installation run the following
  
  ```shell
  $ psql -V
  ```
  You should get an output similar to `psql (PostgreSQL) 9.5.0`

  Start `Postgres`

  ```shell
  $ mkdir -p ~/Library/LaunchAgents
  $ cp /usr/local/Cellar/postgresql/9.5.0/homebrew.mxcl.postgresql.plist ~/Library/LaunchAgents/
  $ launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
  ```

  Create the `postgres` user.

  ```shell
  $ createuser -s postgres
  ```

***
### GitHub
If you have cloned your repo in c9, ignore step 1 

1. To begin with, you should fork the repo under your own username.
This is your own repo where you will push code you work on (unless you create additional feature branches off of this)
Once your chosen development environment is prepared, you will need to get the repo to your machine as follows:

  ```shell
  $ git clone git@github.com:<yourusername>/project_unify.git
  ```
  
2. Add an upstream remote to the main Unify repo from the repository directory: 

  ```shell
  $ git remote add upstream https://github.com/AgileVentures/project_unify
  ```
  for when you want to pull in code from there.

3. Switch to the develop branch: 
  
  ```shell
  $ git checkout develop
  ```

4. It is always good practise to ensure you have the latest code from the main repo's develop branch incase your own is not up to date, so:

  ```shell
  $ git pull upstream develop
  ```

5. Now install all the gems:

  ```shell
  $ bundle install --without production
  ```

6. Set up the database:
    1. `bundle exec rake db:create`
    2. `bundle exec rake db:migrate`
    3. `bundle exec rake db:seed`

7. Make sure all the unit tests are passing:

  ```shell
  $ bundle exec rake spec
  ```

8. Make sure all the acceptance tests are passing:

  ```shell
  $ bundle exec rake cucumber
  ```

9. Go code!