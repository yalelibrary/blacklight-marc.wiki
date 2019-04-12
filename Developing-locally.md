Developing the gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant. The following steps seemed to work for me.

1. Check out `blacklight-marc` gem from our repo into your local filesystem:<br />
   `git clone git@github.com:yalelibrary/blacklight-marc.git`
2. You'll want to setup synchronization so your `blacklight-marc` gem synchronizes with the Vagrant box, which we will then configure to point to the local path so you can test development changes before committing.
In the local mac directory, cd search-frontend
3. Edit your `Vagrantfile` where it sets up synchronized folders:<br />
   `config.vm.synced_folder "/local/folder/where/you/cloned/blacklight", "/home/vagrant/blacklight-marc-6.2.0"`
4. You need to reload Vagrant in order for changes to be reflected:<br />
   `vagrant reload`
5. SSH into Vagrant:<br />
   `vagrant ssh`
6. CD into `search-frontend` project path:<br />
   `cd search-frontend`
7. Use `bundle config` to point to local version of the Vagrant-synced folder from earlier:<br />
   `bundle config local.blacklight-marc /home/vagrant/blacklight-marc-6.2.0`
8. You need to point your `Gemfile` to the remote repo and then whatever git branch you're using locally:
   `gem 'blacklight-marc', github: 'yalelibrary/blacklight-marc', branch: 'your-feature-branch'`
9. Run `bundle install` to make sure it points to right location
10. Once you're done debugging/testing, push up to the repository, you'll want to disable the `bundle config` so it points to the proper location:<br />
   `bundle config --delete local.blacklight-marc`
11. Finally, point your Gemfile to the branch to verify that it works as expected:<br />
    `gem 'blacklight-marc', github: 'yalelibrary/blacklight-marc', branch: 'your-feature-branch'

Once you've tested it, you should be okay to do a pull request back to the `test` branch for code review.

Documentation for how to use the bundle config was taken from here: https://rossta.net/blog/how-to-specify-local-ruby-gems-in-your-gemfile.html