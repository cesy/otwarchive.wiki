Please keep [http://wiki.transformativeworks.org/mediawiki/Vagrant_-_AD%26T our internal wiki's Vagrant page] up to date with this. You can select MediaWiki edit mode and copy and paste.

= Developing with Vagrant =

[https://www.vagrantup.com Vagrant] is a tool that allows us to easily create and install a fully-configured development environment.

== System Requirements ==

== Initial Setup ==

* Install version 4.3.8 or greater of [https://www.virtualbox.org/wiki/Downloads VirtualBox]
* Install version 1.5.0 or greater of [http://www.vagrantup.com/downloads.html Vagrant]

== First Run == 

In a command window, make a new directory for the project and in that directory in a command window.

    vagrant init aooo/archive_of_our_own
    vagrant up

This step will first download and then boot the virtual machine. 

'''Note:''' The download can take a long time -- make sure to set your computer not to go to sleep or else the download will be interrupted. 

The output will look something like:

   vagrant up
   Bringing machine 'default' up with 'virtualbox' provider...
   ==> default: Box 'aooo/archive_of_our_own' could not be found. Attempting to find and install...
       default: Box Provider: virtualbox
       default: Box Version: >= 0
   ==> default: Loading metadata for box 'aooo/archive_of_our_own'
       default: URL: https://vagrantcloud.com/aooo/archive_of_our_own
   ==> default: Adding box 'aooo/archive_of_our_own' (v0.2.0) for provider: virtualbox
       default: Downloading: https://vagrantcloud.com/aooo/archive_of_our_own/version/2/provider/virtualbox.box
   ==> default: Successfully added box 'aooo/archive_of_our_own' (v0.2.0) for 'virtualbox'!
   /Users/jb23/.vagrant.d/boxes/aooo-VAGRANTSLASH-archive_of_our_own/0.2.0/virtualbox/include/_Vagrantfile:5: warning: already initialized constant VAGRANTFILE_API_VERSION
   /Users/jb23/Vagrent/ao3_6/Vagrantfile:5: warning: previous definition of VAGRANTFILE_API_VERSION was here
   ==> default: Importing base box 'aooo/archive_of_our_own'...
   ==> default: Matching MAC address for NAT networking...
   ==> default: Checking if box 'aooo/archive_of_our_own' is up to date...
   ==> default: Setting the name of the VM: ao3_6_default_1394714678350_24584
   ==> default: Clearing any previously set network interfaces...
   ==> default: Preparing network interfaces based on configuration...
       default: Adapter 1: nat
   ==> default: Forwarding ports...
       default: 8081 => 8081 (adapter 1)
       default: 9200 => 8082 (adapter 1)
       default: 3606 => 8083 (adapter 1)
       default: 22 => 2222 (adapter 1)
   ==> default: Running 'pre-boot' VM customizations...
   ==> default: Booting VM...
   ==> default: Waiting for machine to boot. This may take a few minutes...
       default: SSH address: 127.0.0.1:2222
       default: SSH username: vagrant
       default: SSH auth method: private key
       default: Error: Connection timout. Retrying...
       default: Error: Connection timout. Retrying...
       default: Error: Connection timout. Retrying...
   ==> default: Machine booted and ready!
   ==> default: Checking for guest additions in VM...
   ==> default: Mounting shared folders...
       default: /vagrant => /Users/jb23/Vagrent/ao3_6
   ==> default: Running provisioner: shell...
       default: Running: /var/folders/5n/x8lw8pj53gv03fybssbs9_1m000c08/T/vagrant-shell20140313-38265-5agq5u
   Skiping Provisioning provisioned already

Now you have downloaded the Vagrant virtual machine, you can connect to it using the following command:

   vagrant ssh

This will connect you to the Ubuntu virtual machine as the user "vagrant".

==== Keeping Up To Date (vagrant provision) ====

You can keep your Vagrant install up to date with fixes and improvements by running 
 
   vagrant provision

in the same directory as the Vagrantfile, after running '''vagrant up'''. 

=== Clone the GitHub Repository ===

Next, you need to check out a copy of the Archive from GitHub. If you don't have a GitHub account, see [http://wiki.transformativeworks.org/mediawiki/Getting_Started_With_AO3_Coding#Get_a_Github_account Get a GitHub account].

If you intend to edit the Archive files using tools on your host machine, then perform the following step in the folder where you downloaded the Vagrantfile. The files will then be mirrored in the /vagrant folder on the Vagrant guest machine (note the leading slash in /vagrant).


   git clone git@github.com:YOURUSERNAME/otwarchive.git
   Cloning into 'otwarchive'...
   remote: Reusing existing pack: 78163, done.
   remote: Counting objects: 15, done.
   remote: Compressing objects: 100% (12/12), done.
   remote: Total 78178 (delta 5), reused 7 (delta 3)
   Receiving objects: 100% (78178/78178), 41.37 MiB | 745 KiB/s, done.
   Resolving deltas: 100% (56038/56038), done.

If you are going to edit the Archive files directly on the guest virtual machine, you can place them wherever is convenient.

Once you have cloned the repository, add the release version of the Archive upstream so you can keep up to date. 

  git remote add upstream git://github.com/otwcode/otwarchive.git
  git fetch upstream

=== bundle install ===

After connecting with '''vagrant ssh''':

   cd /vagrant/otwarchive/
   bundle install

You will see:

   Using rake (10.1.0)
   ...[long list of gems]...
   Your bundle is complete!
   Use `bundle show [gemname]` to see where a bundled gem is installed.

=== Start Your Unicorns ===

After connecting with '''vagrant ssh''':

   start_my_unicorns

You will see:

<pre>
starting new unicorn master
setting /home/vagrant/app/current to /vagrant/otwarchive
copying config database.yml local.yml redis.yml
  -=t`", /`-.___.
    (_/, `-._.r="
      /|/`--,`}
      \I'  ,//  
 
vagrant@ubuntu:/vagrant/otwarchive$
</pre>

=== Cache the Skins ===

In order to have the Archive skins available, you have to cache them. 

'''Note:''' At the moment, this gets stuck on the Panda Madness skin and hangs -- just use CTRL-C to break out of it, though, and the Archive should work.

After connecting with '''vagrant ssh''', start a console with:

    bundle exec rails c 

In the console paste the bolded command: 

   1.9.3-p545 :001 > '''Skin.where("skins.cached = true and not  ( `skins`.`id` = 887 or `skins`.`id` = 890 or id=928 or id=929 ) ").each{|skin| skin.cache!} '''
     Skin Load (526.1ms)  SELECT `skins`.* FROM `skins` WHERE `skins`.`cached` = 1
      (0.1ms)  BEGIN
   ^C

=== Browse the Archive ===

Point your browser to http://127.0.0.1:8081/

=== Load Autocomplete Data ===

To load the autocomplete data into redis, you have to use the rake task. After connecting with '''vagrant ssh''':

   bundle exec rake autocomplete:load_data

This will take some time to complete. You can continue working on the Archive in the meantime.

= Starting and Stopping the App = 
== Starting ==

  start_my_unicorns

You will see:

  starting new unicorn master
  setting /home/vagrant/app/current to /vagrant/otwarchive
  copying config database.yml local.yml redis.yml
    -=t`", /`-.___.
     (_/, `-._.r="
       /|/`--,`}
       \I'  ,//  
  
   vagrant@ubuntu:/vagrant/otwarchive$

== Stopping ==


  kill_my_unicorns


== Run Resque Jobs ==

After connecting with '''vagrant ssh''':

  start_my_workers

And 

  kill_my_workers

'''Note''': The version of the Archive code being run by the Resque jobs will '''not''' automatically reload new code as you write. So if you change the way any background job works, you will have to kill your workers and start them again before the changes will be reflected in your results.

= Tests =

== Run Cucumber Tests ==

After connecting with '''vagrant ssh''':

To run cucumber tests, use:

  run_cucumber features

This will run all the tests, which might take a while. You can run individual (once the system is set up by the above command) tests in the /features folder using the following syntax:

  export RAILS_ENV=test
  bundle exec rake db:create:all --trace
  bundle exec rake db:schema:load --trace
  bundle exec rake db:migrate --trace
  bundle exec cucumber -f progress -r features features/<folder, or folder/filename, or folder/filename:line-number>

= Troubleshooting = 

== Elasticsearch Problems ==

If your vagrant copy of elasticsearch has problems and the Archive can't connect to it, you may need to restart elasticsearch.

After connecting with '''vagrant ssh'''

  sudo /etc/init.d/elasticsearch restart

== Clear Memcache ==

If you need to dump your Memcache store:

  rails c development

This will load your Rails console in the development environment. You then need to issue the command to dump the store:

  Rails.cache.clear

= Share Your Work with Others =

== Show Your Copy of the Archive to Others ==

* Make sure your Bagrant Archive is started and responding on port 8081 as explained above.
* Create an account at [http://vagrantcloud.com vagrantcloud.com].
* On the command line, go to your Archive Vagrant folder, type in '''vagrant login''' and enter the details you set up at step 2.
* Type '''vagrant share --http 8081''' to enable sharing. It will allocate a URL based on some random name and number to your box. You should be able to access your copy of the Archive over the Internet.

Notes: The share is actually running in the command line/Terminal window where you started it in step 4 -- the share will expire if you terminate the command or close the window. Otherwise, it expires after one hour. You can view any running shares on your account page at vagrantcloud.com and terminate them there.

== Share Your Vagrant via SSH ==

Please see the [http://docs.vagrantup.com/v2/share/ssh.html SSH Sharing instructions at VagrantUp]. Sharing your box via ssh will allow you to collaborate directly with other coders, or enable Systems to troubleshoot problems on your box.