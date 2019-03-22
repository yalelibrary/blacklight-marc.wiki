Developing the gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant. The following steps seemed to work for me.

1. Check out `blacklight-marc` gem from our repo into your local filesystem:<br />
   `git clone git@github.com:yalelibrary/blacklight-marc.git`
2. You'll want to setup synchronization so your `blacklight-marc` gem synchronizes with the Vagrant box, which we will then configure to point to the local path so you can test development changes before committing.
     * Edit your `Vagrantfile` where it sets up synchronized folders:<br />
     `"config.vm.synced_folder "/local/folder/where/you/cloned/blacklight" "/home/vagrant/blacklight-marc-6.2.0"`
3. SSH into Vagrant:<br />
   `vagrant ssh`
4. CD into `search-frontend` project path:<br />
   `cd search-frontend`
5. Use `bundle config` to point to local version of files on Vagrant box:<br />
   `bundle config local.blacklight-marc /home/vagrant/blacklight-marc`
6. Run `bundle install` to make sure it points to right location

You can now use that to develop the Gem. Unfortunately it is not in your synchronized folder. So you could in theory put it somewhere like `/home/vagrant/search-frontend/lib???` or something but I'm not sure what makes sense.

I've just been developing/debugging on Vagrant box and then when you're done:

1. Copy back to local box:<br />
  `vagrant scp default:/home/vagrant/blacklight-marc /home/<username>/code/blacklight-marc`
2. Then commit any changes, do pull requests, etc.

### Caveats

Vagrant commands such as copying files to and from the machine using `vagrant scp` will have to be done in the `search-frontend` machine because they're associated with a specific machine. But then you'll need to make sure any files you copy go into the correct folder (wherever `blacklight-marc` is located),so keep that in mind.

Also in order to test, you'll need the files on the Vagrant box. So getting proper synchronization will be tricky. If you just copy the files into the `search-frontend` folder you're muddying your other repo, so there's no real perfect solution.

It may be possible to add another synchronized folder to the Vagrantfile, I don't know if it supports multiple synchronized folders or not.