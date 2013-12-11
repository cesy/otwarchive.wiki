**Note:** The Archive is designed to run on Linux systems, and therefore uses tools and plugins which are specific to Linux. Any future developments to aid caching, scalability etc, will be done with the sole purpose of improving how it works on its Linux production environment. So although as of the end of 2013, it is possible to get it running on Windows, it isn't recommended.

This document assumes that you are comfortable with the Windows command line and starting/stopping services.

# Top level process
To install the Archive, you will need to install the following (preferably in this order):
* Ruby 1.9.3 - http://rubyinstaller.org/
  This is the bit that “runs” the code.
* MySQL - http://dev.mysql.com/downloads/
  The Archive keeps all its data in a MySQL database, and also needs one for the tests. 
  Run it as a service on its default port 3306.
* Redis – http://freshclickmedia.co.uk/2013/09/installing-redis-on-windows/ 
  Redis is an in-memory database which is faster than MySQL. To avoid going back to read data from MySQL every time it is needed, the Archive stuffs data into Redis as it goes along, so that the next request for the same data will be quicker. The Archive will not run without Redis. 
  Run it as a service on the default port 6379.
* Java JDK 1.7 - http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html 
  This is required for Elasticsearch, which is a Java application. Make sure JAVA_HOME is set to the JDK root folder in your Environment Variables.
* Elasticsearch – http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service-win.html  
  This is the search engine that powers most of the lists you see on the Archive (eg: Works or Bookmark listings). 
  Run it as a service on its default port range 9200-9300.
* ImageMagick - http://www.imagemagick.org/script/binary-releases.php
  This is a dependency  for one of the Gems we use. The tests won’t run without it.
* Memcache (optional) – http://zurmo.org/wiki/installing-memcache-on-windows 
  You will need this if you want to work on caching-related features, but it is not required to run the Archive and hasn't yet been tested on Windows.
* RubyMine (optional) – http://www.jetbrains.com/ruby/  
  The Archive has a community license for this fully-featured Ruby IDE. Though this guide gives you the command line instructions that would be used in Linux, most of those commands can be run by configuring tasks in RubyMine’s Run environment, so it is well worth reading their documentation and setting those up if you’re the kind of Windows user who isn’t keen on the command prompt! 

Make sure you know exactly where all these applications are and what ports they use if they are not the ones we’ve listed above.

# Installing the Archive
## Get the code
[[[Follow the instructions on the wiki at http://wiki.transformativeworks.org/mediawiki/Getting_Started_With_AO3_Coding#Setting_Up]]] to obtain a copy of the code from Github and set up Dropbox. (Dropbox is a simple way of showing other people your work on a Webdev as they won’t be able to see the Archive running on your local machine, but alternatively, you can just push and pull from Github each time you want to synchronise your Windows machine and the Webdev)
## Configure the application
The live Archive runs on Unicorn HTTP web servers. However, Unicorn doesn’t work on Windows, so you’ll have to substitute Thin instead. To do this, simply add the following lines at the end of the Gemfile in the root of otwarchive:
`group :mswin do
  # Windows alternative to unicorn
  gem "thin"
end`
## Install the application
Make sure that the Ruby executable is in the path, then with otwarchive as your current directory, run the following commands:
`bundle install
bundle exec seed`
When it has finished doing all that, then the following command will start up the Thin web service and run the app:
`C:\Ruby193\bin\ruby.exe D:/Dropbox/OTW-Projects/otwarchive/script/rails server -b 127.0.0.1 -p 3000 -e development`
(Or you can let RubyMine magically work it out for you)

# Things you might have to fix
## Autocomplete
Autocomplete relies on data in Redis. This needs to be loaded whenever it changes; on the production server (“Beta”), this task is automated, but on your Windows installation, you will have to load the data yourself. There is a load_autocomplete_data Rake task in /lib/tasks which takes care of this.
Make sure Redis is running as a service, and run the following task:
`RAILS_ENV=staging rake autocomplete:load_data`
You should be able to see some autocomplete results on your copy of the Archive within a few minutes.