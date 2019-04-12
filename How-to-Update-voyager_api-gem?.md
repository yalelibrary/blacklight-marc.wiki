Updating voyager_api gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant.

1. Inside the local search-frontend: cd search-frontend, start vagrant box if your vagrant hasn't started yet: vagrant up
2. SSH into Vagrant: vagrant ssh
3. Inside the vagrant, check out voyager_api gem from /home/vagrant: git clone git@github.com:yalelibrary/voyager_api.git
   voyager_api should be in the same directory with search-frontend inside the vagrant.
4. Exit out vagrant back to local: exit
5. Setup synchronization, so your local voyager_api gem synchronizes with the Vagrant box, which we will then configure to 
   point to the local path so you can test development changes before committing. 
   In the local mac directory, if you are not in the search-frontend directory: cd search-frontend
6. Edit your Vagrantfile from search-frontedn where it sets up synchronized folders:
   config.vm.synced_folder "/local/folder/where/you/cloned/voyager_api", "/home/vagrant/voyager_api"
7. Reload Vagrant in order for changes to be reflected: vagrant reload
8. SSH into Vagrant: vagrant ssh
9. cd into search-frontend project path: cd search-frontend
10. Use bundle config to point to local version of the Vagrant-synced folder from earlier:
    bundle config local.voyager_api /home/vagrant/voyager_api
11. Point your Gemfile to the remote repo and then whatever git branch you're using locally: 
    gem 'voyager_api', github: 'yalelibrary/voyager_api', branch: 'your-feature-branch'
12. Run bundle install to make sure it points to right location: bundle install
13. Once you're done debugging/testing, push up to the repository, disable the bundle config so it points to the proper 
    location: bundle config --delete local.voyager_api
14. Point your Gemfile to the branch to verify that it works as expected:
    gem 'voyager_api', github: 'yalelibrary/voyager_api', branch: 'your-feature-branch'
    Once you've tested it, you should be okay to do a pull request back to the test branch for code review.
15. After the code merged, remove 'your-feature-branch' from your Gemfile:
    gem 'voyager_api', github: 'yalelibrary/voyager_api'
16. Pull request for this change to github for the production use

Documentation for how to use the bundle config was taken from here: https://rossta.net/blog/how-to-specify-local-ruby-gems-in-your-gemfile.html