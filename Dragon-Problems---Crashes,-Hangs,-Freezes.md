#FAQ

Many, many, many users report problems with  Dragon and related tools crashing, hanging, freezing, etc. Sometimes this is in pure vanilla Dragon installations. Sometimes it is with add-on packages like KnowBrainer. While sometimes the problems may be specifically related to the add-on packages.

TBD: [[Collection of Reports of Dragon/KnowBrainer etc. crashes hangs and freezes]]

This often happens for new users. 
* It is quite annoying that many longtime users will say "I can't see the problem,  it must be you, your  profile must be corrupt, re-create your profile,  reinstall from scratch...".   
*  I was 1 of these new users  who reported many such problems
*  undoubtedly over time one learns not to do things that have caused such problems,  whether consciously or unconsciously.

This wiki page will  hopefully  help others avoid these problems more quickly.


## The usual suspects

### Corrupt User Profile - Probably not, but create a new one anyway

KnowBrainer forum users will nearly always tell the new user reporting such problems that there profile is probably corrupt and that they should be created from scratch. 

While this is often not the case,  it is also a fairly good idea to  be able to rebuild a user profile from scratch at the drop of a hat. It should not take very long. You should not be doing lots of training that would make it take long. 

## Slowness caused by Dragon saving stuff

Widely recommended to disable the following

 DragonBar > Options > Data
* [ ]  store corrections and archive
* [ ]  conserve disk space required by user profile
*  disk space  reserved for playback - Set to a small number, e.g. 100 MB
*  save recorded dictation with document [Never]

Do not run accuracy tuning

## Speed vs Accuracy

Widely recommended, set the slider on  DragonBar >  options >  speed verses accuracy to fastest response

##  Dragon "go to sleep" --> stalls

Widely recommended to avoid using Dragon's  GoToSleep command.

Why? Dragon must actually be continually listening to the microphone for the wake up command. And apparently that queue of inputs gets big and causes stalls.

It is better to say "microphone off" than "go to sleep"

The option Dragon bar >options >miscellaneous >put the microphone to sleep after ??  minutes of silence often causes problems.
*  some recommend Setting this value to  the maximum, 120 minutes -  but even this causes problems

Various add-ons...  

E.g. I (Ag)  have an AutoHotKey script that turns microphone off when it sees that it  has gone to sleep.

Some report that using a PTT  press to talk switch is much better. Unfortunately not all of us have that ability

But in any case: avoid using Dragon's go to sleep feature





## Many Hangs Occur When Dragon Gathers Vocabulary on Application & Window Switches

It took me (Ag) a very long time to figure out that many of my stability problems with Dragon occurred
* when I switched between applications
*  especially when I switched between HTML-based applications like Thunderbird or a web browser like Chrome
*  often not immediately,  but shortly thereafter

I felt especially vindicated when others  posted the same issue
[Disabling Dragon gathering vocabulary on application switches](https://www.knowbrainer.com/forums/forum/messageview.cfm?catid=4&threadid=35982&highlight_key=y)
...  most of my Dragon lockups appear to occur whenever I switch between tabs and applications ...

I got great benefit by disabling many of Dragon's features  that stand new apps and windows  for vocabulary.

TBD:  rework  my answer to the post above so that the format fits here:

Amen brother! I am so glad to hear that I am not the only person who has encountered such problems. I was so frustrated with Dragon until I figured this out. I have disabled As much of this stuff as I have been able to find:

The two biggies seem to be

DragonBar > Options

... > Commands > [ ] Enable HTML support
 ^^ Which I have disabled, or rather not enabled

... > Miscellaneous > [ ] Voice-enable menus, buttons, and other controls, excluding
 ^^ which I have again not enabled


---+ more details

Basically, I went and disabled everything that sounded like it might possibly affect performance. And then only added back if I found that Dragon functionality was dramatically reduced.


From DragonBar > Options

... > Commands

* [ ] ** Enable HTML support <-- i.e. I have disabled HTML support
* [ ] Enable desktop search commands <-- i.e. I have disabled desktop search commands, since I sometimes dump a lot of stuff on my desktop and searching it can slow things down
* [ ] Enable launching from the Start menu
* [ ] Enable launching from the desktop

In the "More commands" dialogue I have everything disabled
* [ ] Enable Natural Language Commands ... disabled for Microsoft Word/Excel/PowerPoint/Corel WordPerfect
* [ ] Enable Twitter post commands


... > Miscellaneous
* [ ] Use menus that are compatible with screen readers
* [ ] ** Voice-enable menus, buttons, and other controls, excluding
  ^^ at the moment I disable all of these menus buttons and other controls, i.e. I have no excluding list, but I am considering re-enabling it and then adding applications as I encounter problems

---

Disabling HTML support had the biggest effect.

I was not at all sure that the stuff on the ...> Miscellaneous option tab/pane mattered, but a quick Google found me the following on the Nuance Dragon FAQ:

https://www.nuance.com/products/help/dragon15/dragon-for-pc/enx/dpg-cp/Content/CommandandControl/menus_buttons_other_controls.htm

Turning off voice-enabling for menus, buttons, and other controls

Dragon allows users to navigate menus, click buttons, or work with other screen elements by voice. If you don't use this feature, you can disable it to help improve Dragon's speed.


---

Dragon's documentation says that the HTML support applies only to Internet Explorer and Chrome. But I think it is highly likely that it also applies to Microsoft Edge and quite possibly Mozilla Firefox.

I am not 100% sure, but I think that the HTML Dragon setting seems to apply to Thunderbird, the email program that used to come from Mozilla. like Firefox, much of Thunderbirds user interface is based on HTML. And I think that Dragon may well be parsing lots of links in the user interface as you move from one email to another. In fact, I have a sneaking suspicion that it is parsing all of the HTML in a Thunderbird folder listing (which in my case may have several thousand messages), not just those that are visible.

I wish that there was selectivity, that I could enable or white list HTML parsing only for certain applications and windows and webpages within the HTML-based applications.

It would be nice, it might be possible, that the "voice-enabled menus buttons and other controls excluding" list might interact with the HTML support. It would be nice if you could voice-enabled menus etc. and enable HTML, but where adding Thunderbird to the excluding list might excluded from the HTML support.


## Hangs in Commands

When a dragon Advanced Scripting command hangs, it sometimes hangs all of Dragon unrecoverably.

 you can often find out which command is causing this problem.

 furthermore, you can design  many such commands to be asynchronous -  i.e. returning to Dragon before the command is actually finished.

( One nice feature of my AutoHotKey scripts is that often the next invocation of the same command will cancel the existing installed  instance. But not always)



