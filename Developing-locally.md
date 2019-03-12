Developing the gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant. The following steps seemed to work for me.

1. Check out `blacklight-marc` gem from our repo into your local filesystem:<br />
   `git clone git@github.com:yalelibrary/blacklight-marc.git`
2. You'll need to `cd` into the project folder to run the `vagrant` commands since they're associated with specific machines.
3. Install vagrant scp for copying files back and forth:<br />
   `vagrant plugin install vagrant-scp`
4. Copy repo file path to vagrant box:<br />
   `vagrant scp /home/<username>/code/blacklight-marc default:/home/vagrant`
5. SSH into Vagrant:<br />
   `vagrant ssh`
6. CD into `search-frontend` project path:<br />
   `cd search-frontend`
7. Use `bundle config` to point to local version of files on Vagrant box:<br />
   `bundle config local.blacklight-marc /home/vagrant/blacklight-marc`
8. Run `bundle install` to make sure it points to right location

You can now use that to develop the Gem. Unfortunately it is not in your synchronized folder. So you could in theory put it somewhere like `/home/vagrant/search-frontend/lib???` or something but I'm not sure what makes sense.

I've just been developing/debugging on Vagrant box and then when you're done:

1. Copy back to local box:<br />
  `vagrant scp default:/home/vagrant/blacklight-marc /home/<username>/code/blacklight-marc`
2. Then commit any changes, do pull requests, etc.

### Caveats

Vagrant commands such as copying files to and from the machine using `vagrant scp` will have to be done in the `search-frontend` machine because they're associated with a specific machine. But then you'll need to make sure any files you copy go into the correct folder (wherever `blacklight-marc` is located),so keep that in mind.

Also in order to test, you'll need the files on the Vagrant box. So getting proper synchronization will be tricky. If you just copy the files into the `search-frontend` folder you're muddying your other repo, so there's no real perfect solution.

It may be possible to add another synchronized folder to the Vagrantfile, I don't know if it supports multiple synchronized folders or not.