Developing the gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant. The following steps seemed to work for me.

1. Check out `blacklight-marc` gem from our repo into your local filesystem:<br />
   `git clone git@github.com:yalelibrary/blacklight-marc.git`
2. Install vagrant scp for copying files back and forth:<br />
   `vagrant plugin install vagrant-scp`
3. Copy repo file path to vagrant box:<br />
   `vagrant scp /home/<username>/code/blacklight-marc default:/home/vagrant`
4. SSH into Vagrant:<br />
   `vagrant ssh`
5. CD into `search-frontend` project path:<br />
   `cd search-frontend`
6. Use `bundle config` to point to local version of files on Vagrant box:<br />
   `bundle config local.blacklight-marc /home/vagrant/blacklight-marc`
7. Run `bundle install` to make sure it points to right location

You can now use that to develop the Gem. Unfortunately it is not in your synchronized folder. So you could in theory put it somewhere like `/home/vagrant/search-frontend/lib???` or something but I'm not sure what makes sense.

I've just been developing/debugging on Vagrant box and then when you're done:

1. Copy back to local box:<br />
  `vagrant scp default:/home/vagrant/blacklight-marc /home/<username>/code/blacklight-marc`
2. Then commit any changes, do pull requests, etc.
