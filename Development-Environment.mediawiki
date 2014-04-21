=Developing with Vagrant=

Vagrant is a tool that allows us to easily create and install a fully-configured development environment.

==System Requirements==

==Initial Setup==

#Install virtualbox: https://www.virtualbox.org/wiki/Downloads at least version 4.3.8
#Install vagrant: http://www.vagrantup.com/downloads.html at least version 1.5.0

== First run == 

In a command window, make a new directory for the project and in that directory in a command window.

  vagrant init aooo/archive_of_our_own
  
  vagrant up

This step will first download and then boot the virtual machine. 

NOTE: the download can take a long time -- make sure to set your computer not to go to sleep or else the download will be interrupted. 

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

You can keep your vagrant install up to date with fixes and improvements by running 
 
   vagrant provision

in the same directory as the Vagrantfile, after running '''vagrant up'''. 

=== Clone the Github repository ===

Next, you need to check out a copy of the Archive from Github. If you don't have a Github account, see [http://wiki.transformativeworks.org/mediawiki/Getting_Started_With_AO3_Coding#Get_a_Github_account Get a Github account].

If you intend to edit the Archive files using tools on your host machine, then perform the following step in the folder where you downloaded the Vagrantfile above. The files will then be mirrored in the /vagrant folder on the Vagrant guest machine (note the leading slash in /vagrant).


   git clone git@github.com:YOURUSERNAME/otwarchive.git
   Cloning into 'otwarchive'...
   remote: Reusing existing pack: 78163, done.
   remote: Counting objects: 15, done.
   remote: Compressing objects: 100% (12/12), done.
   remote: Total 78178 (delta 5), reused 7 (delta 3)
   Receiving objects: 100% (78178/78178), 41.37 MiB | 745 KiB/s, done.
   Resolving deltas: 100% (56038/56038), done.

If you are going to edit the Archive files directly on the guest virtual machine, you can place them wherever is convenient.

=== bundle install ===

After connecting with '''vagrant ssh''':

   cd /vagrant/otwarchive/
   bundle install

You will see:

   Using rake (10.1.0)
   ...[long list of gems]...
   Your bundle is complete!
   Use `bundle show [gemname]` to see where a bundled gem is installed.

=== Start your unicorns ===

After connecting with '''vagrant ssh''':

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

=== Caching the skins ===

In order to have the archive skins available, you have to cache them. 

Note: at the moment, this gets stuck on the Panda Madness skin and hangs -- just use CTRL-C to break out of it, though, and the archive should work.

After connecting with '''vagrant ssh''', start a console with:

    bundle exec rails c 

In the console paste the bolded command: 

   1.9.3-p545 :001 > '''Skin.where(cached: true).each{|skin| skin.cache!}''' 
     Skin Load (526.1ms)  SELECT `skins`.* FROM `skins` WHERE `skins`.`cached` = 1
      (0.1ms)  BEGIN
   ^C

=== Browse the archive ===

Point your browser to http://127.0.0.1:8081/

=== Loading autocomplete data ===

To load the autocomplete data into redis, you have to use the rake task:

After connecting with '''vagrant ssh''':

   bundle exec rake autocomplete:load_data

This will take some time to complete. You can continue working on the archive in the meantime.