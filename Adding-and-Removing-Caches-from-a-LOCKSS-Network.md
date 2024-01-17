
* 1 [Adding a Cache (MetaArchive Tech Team)](#AddingandRemovingCachesfromaLOCKSSNetwork-AddingaCache(MetaArchiveTechTeam))
* 2 [Removing a Cache from the Network](#AddingandRemovingCachesfromaLOCKSSNetwork-RemovingaCachefromtheNetwork)
* 3 [Modifying a Cache](#AddingandRemovingCachesfromaLOCKSSNetwork-ModifyingaCache)
	+ 3.1 [Migrating to a New Cache](#AddingandRemovingCachesfromaLOCKSSNetwork-MigratingtoaNewCache)
	+ 3.2 [Change Cache IP Address](#AddingandRemovingCachesfromaLOCKSSNetwork-ChangeCacheIPAddress)
	+ 3.3 [Changing Cache Hostname](#AddingandRemovingCachesfromaLOCKSSNetwork-ChangingCacheHostname)
		- 3.3.1
		- 3.3.2 [Resources](#AddingandRemovingCachesfromaLOCKSSNetwork-Resources)
* 4 [Modifying the Network](#AddingandRemovingCachesfromaLOCKSSNetwork-ModifyingtheNetwork)
	+ 4.1 [Changing LOCKSS Versions Across Network](#AddingandRemovingCachesfromaLOCKSSNetwork-ChangingLOCKSSVersionsAcrossNetwork)




MetaArchive Technical Network

Cache Administration: Adding and Removing Caches from the Network

This is document applies to LOCKSS 1.X only and is written for the MetaArchive technical team.

Adding a Cache (MetaArchive Tech Team)
======================================

1. MetaArchive member institution completes the steps from [LOCKSS Installation & Upgrade Manual](/private-documentation/MetaArchive-Cooperative/Network-Administrators/LOCKSS-Installation-&-Upgrade-Manual), ending with installing the port monitoring cron script.
2. Add the new server to Cache Manager
	1. [Create the cache definition file](/private-documentation/MetaArchive-Cooperative/Technical-Team/HowToAddDeleteCache) for [Cache Manager](/private-documentation/MetaArchive-Cooperative/Knowledge-Base/Cache-Manager).
3. Add the new server to Conspectus. -- Kurt drafting   

	1. Note: This is different from adding a [Content Provider to Conspectus](https://wiki.metaarchive.org/interwiki/index.php/Program_Manager_Documentation#Adding_.26_Retiring_Content_Providers_.26_Users_to_Conspectus), for a member to stage AUs. This is letting Conspectus know about the cache so it can generate Preservation Status Records
4. Add the new server to the LOCKSS network
	1. Add the cache to header.xml and run update script.
		1. Add a value to the id.initialV3PeerList list for the new cache. E.g.  
		 <!--  128.118.88.50 psu-2015 [metaarch1prod.dlt.psu.edu](http://metaarch1prod.dlt.psu.edu) →  
		<value>TCP:[128.118.88.50]:9729</value>
		2. Run update script to regenerate lockss.xml.
5. Enable tConspectus to see the new LOCKSS server
	1. Add Conspectus IP to Cache Admin ACL in the LOCKSS GUI.
6. Add the new server to Nagios Monitoring
	1. Register the cache in Nagios for reporting.

There is a missing step about firewall rule maintenance (e.g. a list of IP addresses each member needs to configure in their firewalls).  These files are in /home/metaarchive/admin/network/ips on the admin server and appear to use the yml files for cache manager as input.  These files are probably maintained by /home/metaarchive/admin/network/ips/update and it uses the YML files from step 11 to update firewall lists.  yada yada yada

Removing a Cache from the Network
=================================

* Look at AUs on the cache and make a plan for either recrawling content on other caches (for live AUs) or doing proxy crawls (for offline AUs) [Hannah]
* Delete the cache’s PeerList entry from header.xml and run update script to recompile lockss.xml. [Bill/Chris]
	+ Need to be metaarchive user
	+ /home/metaarchive/admin/lockss/config/header.xml
	+ (/home/metaarchive/admin/lockss/config/update)
* Remove cache from Conspectus [Kurt]
	+ Remove disks
	+ Remove peer identities
	+ Remove preservation status records (may require asking Kurt to do this directly in the database)
	+ Remove caches
* Remove home directories from admin [Chris]
* Remove keys from SSL keystore [Chris]
	+ As the metaarchive user, run ~/genkeys/3-keytool.sh
	+ The 3-keytool script will prompt for network, then allow you to select remove
	+ The current keystore will be archived before being updated
* [Remove cache definition file](https://wiki.metaarchive.org/interwiki/index.php/HowToAddDeleteCache#Yml_Files.2C_contain_cache_info) for Cache Manager. [Bill/Chris]
	+ Need to be metaarchive user
	+ The yml files also update the allow lists
	+ The update script will have to be run in /network/ips/
* Remove the cache from nagios. [Chris]
* Cache scrubs data

Modifying a Cache
=================

Migrating to a New Cache
------------------------

Change Cache IP Address
-----------------------

1. [Update YML files for cache](https://wiki.metaarchive.org/interwiki/index.php/HowToAddDeleteCache#Yml_Files.2C_contain_cache_info)
2. Update the IP in Cache Manager
3. Modify the peer entry for cache in \home\metaarchive\admin\lockss\config\header.xml and run the update script to recompile lockss.xml.
4. [Update cache definition in Conspectus](https://conspectus.metaarchive.org/admin/lockss_monitor/cache/)
5. Update cache definition in Nagios
6. If the member hosts AUs that are restricted to internal network traffic, request members to update local and enterprise firewalls.

Changing Cache Hostname
-----------------------

1. [Update YML files for cache](https://wiki.metaarchive.org/interwiki/index.php/HowToAddDeleteCache#Yml_Files.2C_contain_cache_info)
2. Update the hostname in Cache Manager
3. Update peer entry for cache in \home\metaarchive\admin\lockss\config\header.xml
4. [Update cache definition in Conspectus](https://conspectus.metaarchive.org/admin/lockss_monitor/cache/)
5. Update cache definition in Nagios
6. [Generate SSL keys on the admin server and install them on the cache server](https://wiki.metaarchive.org/interwiki/index.php/HowToGenerateMaintainSSLKeys).

### 

### Resources

* [MetaArchive CentOS 7/8 Installation & Upgrade Manual](/private-documentation/MetaArchive-Cooperative/Network-Administrators/LOCKSS-Installation-&-Upgrade-Manual)
* [Classic LOCKS System Manual](https://lockss.github.io/administrators/classic-lockss/)
* [How To Add Delete Cache](https://wiki.metaarchive.org/interwiki/index.php/HowToAddDeleteCache), MetaArchive InterWiki, 28 January 2014
* [Cache Finalize](https://wiki.metaarchive.org/interwiki/index.php/CacheFinalize), MetaArchive InterWiki, 18 October 2010
* [Program Manager Documentation](https://wiki.metaarchive.org/interwiki/index.php/Program_Manager_Documentation), MetaArchive InterWiki, 4 December 2019

[Cache Configuration](https://wiki.metaarchive.org/metawiki/index.php/Cache_Configuration), MetaArchive MetaWiki, 25 February 219

Modifying the Network
=====================

Changing LOCKSS Versions Across Network
---------------------------------------

* [LOCKSS.org/repo](http://LOCKSS.org/repo) points to where LOCKSS versions are located as RedHat Package Manager (.rpm) files.
* MetaArchive has its own network-wide LOCKSS version repo located at [admin.metaarchive.org/lockss/rpm/](http://admin.metaarchive.org/lockss/rpm/)
	+ For RedHat 7, installations are managed using [YUM](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-yum)
	+ For RedHat 8, installations are managed using [DNF](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/managing-software-packages_configuring-basic-system-settings)
* If [**dnf-automatic**](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/managing-software-packages_configuring-basic-system-settings#automating-software-updates_updating-software-packages) is turned on, then LOCKSS will automatically update.  For most institutions, their caches should have dnf-automatic activated.
* Nagios or Apache logs can show which version of LOCKSS is running on a cache

Assumes incremental change without breaking dependency changes. Significant updates may require individual attention and upgrade strategies.

1. Update LOCKSS installer in MetaArchive’s YUM repository and publish changes.
2. Inform ma\_dev of change to a new LOCKSS version and request reports of problems when they apply package updates.

  


  


\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

  


* Update AU Status to Retire [cease crawling, cease polling “discontinue preservation”]
	+ When members request
	+ When members exit the network
	+ Hannah: "I also think that we shouldn't be 'retiring AUs' anymore - after talking to Clay, it sounds like it actually makes it really hard to go find and delete them later."
* Delete retired AUs?
	+ “If we are wanting to deactivate AUs from former members (Boston College, for example), there is another step where Clay can go in and delete the data off the caches (from my notes from Matt) - we might want to consider this if we actually want to free up space, rather than just stop crawling” -- Hannah in Tech TEam notes
* Is any of this handled automatically by Conspectus when a content provider is archived?