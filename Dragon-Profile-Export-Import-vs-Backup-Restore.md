== Inspired by KnowBrainer forum post(s) == 
* Import & BackUp - What is the difference
* From <https://www.knowbrainer.com/forums/forum/messageview.cfm?catid=4&threadid=35930&highlight_key=y#189560> 

This question was also one of the first I asked  dune after joining the KnowBrainer forum's. (TBD: link)

== Backup/Restore vs 

Dragon User Profile Backup/Restore User Profile stores the backup inside your user profile folder/directory itself. That's a bit funky, as I try to explain below. You  have some control over when these profile  backups are made. Not that much over the number of such profiles. You don't get to specify a name for the backup. Because of that it can be hard to track  exactly  which backup came before or after you made a change.  

Dragon User Profile Export / Import gives you more control.   The exported profiles are stored completely separate from the "active" Dragon user profiles.  You can store them on a USB or cloud drive. There is almost no limit on how many of these you can keep around.  You can give exported profiles meaningful names.  You can place descriptive text files insides on, although Dragon doesn't  provide any support for examining such.

The book "Dragon for Dummies" says that export/import is used to transfer Dragon user profiles between systems and users.  How To Transfer Dragon User Profiles - dummies.   This suggests that the  exported format is a little bit more portable than the format  used to store the active user profiles  themselves,  or the  backups Dragon stores within the user profile.
	• NOTE: I have NOT compared  exported profiles  to Dragon's active/current or  backup profiles
	• Lunis et al  reporting that you can simply copy around your Dragon user profile  directory  the just that there is not much nonportable stuff  in the actual Dragon profile tree
	C:\Users\USER-NAME\AppData\Local\Nuance\NS15\Users\PROFILE-NAME
	• If Dragon were being actively developed I would expect that  eventually  copying around  the raw user profile will have problems that the exported  profile  avoids

== Where "active"  Dragon user profiles live

Dragon's directory of user profiles known to  DragonBar>Manage Profiles
	• C:\Users\USER-NAME\AppData\Local\Nuance\NS15\Users

Inside each user profile,  there is a current profile, and there may be a backup directory tree.  
Searching for the options.ini files reveals some details of Dragon's profile current and backup structyure

* …/NS15/Users/My-Current-Profile/current/options.ini
* …/NS15/Users/My-Current-Profile/backup/options.ini

* …/NS15/Users/Profile1/current/options.ini
* …/NS15/Users/Profile1/backup/options.ini

* …/NS15/Users/Profile2/options.ini

Note, however, that Dragon  may have multiple backups available to restore than it has backup*/options.ini files  stored in the directory tree.

== Example: How I use Exported Profiles ==

I am currently keeping my Dragon user profiles in
	• C:\Users\USER-NAME\Desktop\DgnProf
… I used to keep them in C:\DgnProf,  new mitigate Windows path name length limits,   but I also like them to be  backed up automatically  some cloud  service like Microsoft OneDrive,  and such services tend to backup your desktop by default.

I currently have 92 exported profiles hanging around. With names like
	• ./OLD-PROFILES/UUUU--B82v1.x-bad-recognition-errors_EXPORTED_2021-07-18_11h25m48s_.dgn-prof-dir
	• ./OLD-PROFILES/UUUU--B64v5_GOOD-PLACE_DragonCommands_EXPORTED_2021-02-09_13h44m27s_.dgn-prof-dir
	• ./OLD-PROFILES/UUUU--B68v2__GOOD_PLACE__BIG_VOCAB_DELETE__COMMANDS___EXPORTED_2021-03-24_22h41m51s_.dgn-prof-dir
	
	• ./BASELINE/##0=NEW-rm-DELETED=B91v0.1_EXPORTED_2021-08-13_17h03m35s_.dgn-prof-dir
	• ./BASELINE/##1=NEW-rm-DELETED+ACTIVATED=B91v0.2_EXPORTED_2021-08-13_18h08m48s_.dgn-prof-dir
	
As you can see I put a lot of information in the names of these exported profiles.   (Hence my dislike of Windows' ~256  character pathname limit.)

== Dragon User Profiles and (internal)  backup ==

Dragon Backup/Restore User Profile stores the backup inside your user profile folder/directory itself. That's a bit funky, so let me try to be more clear.

C:\Users\USER-NAME\AppData\Local\Nuance\NS15\Users
^^ This is the folder/directory where the "active"  user  profiles, i.e. the profiles that Dragon knows about and displays when I run DragonBar>Manage Profiles.

Inside the NS15/Users directory above, there  is a folder/directory for each Dragon user profile. Note that you can have Several Dragon user profiles  for each  Windows user.  I currently have 8 such  Dragon user profiles, all  belonging to a single Windows user account. 

Note:  I don't need or use all 8 of those  Dragon user profiles.    
	• I typically only use one profile  for weeks at a time. 
	• I often have an old profile left around
		○ e.g. one which I was using until last week, but it started getting slow,  or, as some people  on  this KnowBrainer forum suggest,  "corrupted".  So I set this old  profile aside  and have  which to using a new profile created from scratch.  
	• Two profiles I created  just  use as examples. 
	• Some of the other profiles are just for debugging "emergencies"
		○ Fresh profiles that I can switch to  when my primary profiles are having trouble,  e.g. when I am unsure as to whether the performance problems I'm having are due to my active profile being corrupted, microphone problems, RF Interference, and noise, …
		○ It doesn't take that long to create a completely new profile  for debugging,  but having a few around  makes it even faster.
	
 For this write up, let me just assume that I have three Dragon user profiles of interest

…/NS15/Users/My-Current-Profile
…/NS15/Users/Profile1
…/NS15/Users/Profile2

	-  as I mentioned above, I created "Profile1" and "Profile2"  just to help with this example

I.e. "My-Current-Profile" and "Profile1" and "Profile2"  are what I call Dragon user profiles.   Dragon sometimes calls these simply "users"   But that is easily confused with the Windows concept of user, e.g. as appears in C:\Users\USER-NAME, hence my preference  for the longer phrase "Dragon user profiles".

If you search for "options.ini" files under C:\Users\USER-NAME\AppData\Local\Nuance\NS15\Users you will find at least one in every active Dragon user profile directory tree:

…/NS15/Users/My-Current-Profile/current/options.ini
…/NS15/Users/Profile1/current/options.ini
…/NS15/Users/Profile2/options.ini

 If  one of Dragon's internal backups has been created in one of those  Dragon user profiles you will also see
…/NS15/Users/My-Current-Profile/backup/options.ini
…/NS15/Users/Profile1/backup/options.ini

C:\Users\USER-NAME <---  Windows per user directory
	• …\AppData\Local\Nuance\NS15\Users   <---  Dragon's user profiles directory
		○ …/NS15/Users/My-Current-Profile <--  my currently active profile
			§ …/current <---  okayed, this is actually my active profile within my user profile directory
				□ …/current/options.ini
			§ …/backup <---  this is Dragon internal backup of the user profile
				□ …/backup/options.ini
		○ …/NS15/Users/Profile1
			§ …/current/options.ini
			§ …/backup/options.ini
		○ …/NS15/Users/Profile2
			§ …/current/options.ini
			^^ Profile2 has not yet had a Dragon backup created, so backup/options.ini  does not exist
In addition to
	• C:\Users\USER-NAME\AppData\Local\Nuance\NS15\Users
		○ DRAGON-PROFILE-NAME\current
		○ DRAGON-PROFILE-NAME\backup
	You will also see
		○ DRAGON-PROFILE-NAME\backup2
	But this is not appear to be another backup

I usually only see one of these internal Dragon backup trees. I.e. at most two options.ini files, current/options.ini and backup/options.ini

However… when you run the Dragonbar>Profiles>Manage User Profiles>Restore you get given several options
	• 
So obviously there is more going on here. Like incremental backups.

But in any case, I don't seem to be able to put anything useful into the Description field of these Dragon internal backups.

From <https://www.knowbrainer.com/forums/forum/messagepost.cfm?postaction=reply&catid=4&threadid=35930&messid=189560&STARTPAGE=1&parentid=189560> 


