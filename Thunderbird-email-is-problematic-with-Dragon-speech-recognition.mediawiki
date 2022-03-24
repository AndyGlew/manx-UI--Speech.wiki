Mozilla Thunderbird is an email  program, popular with those of us who prefer open-source software.

Mozilla Thunderbird can be used  via Dragon speech recognition.  But it can be awkward, even unpleasant.


== [[Unmodified keyboard shortcuts]] ==

Thunderbird's  key-bindings are quite unfriendly to speech recognition. 

Many Thunderbird keyboard shortcuts use no modifiers. E.g. plain "J"  will mark a message as junk -  no control key, no alt key, ...

These [[Unmodified keyboard shortcuts]] (a particular case of [[printable prefix key-bindings)  may be quite convenient for keyboard users. However, for a speech recognition user they can cause big problems.   a simple speech recognition error producing dictation may cause a cascade of problems,  resulting in loss of email.

I (Ag) found this problematic enough that I wrote AutoHotKey code to disable all unmodified keystrokes in certain  Thunderbird windows.    this made Thunderbird usable, but was still awkward.

Furthermore, Thunderbird  keyboard shortcuts are extremely context-sensitive. Not just on which window is active, which Dragon can handle, but also depending on which user interface  components are active.    standard Dragon scripting cannot handle much of this context sensitivity. AutoHotKey can do a better job, but it's still annoying to deal with.

== [[cannot just automate in JavaScript]] ==

You would think that it should be possible to automate a lot of things in Thunderbird JavaScript.

Not true. Thunderbird has greatly restricted the power of its scripting systems. Probably for security reasons.

== [[Stalls]] ==

Many stalls in  using Dragon in Thunderbird, at least until I realized that I need to disable parsing many GUI elements.





== Personal experience Ag ==

Personal experience:  I (Ag)  used Mozilla Thunderbird as my primary email system 2019-2021.
*  motivations: 
** working  in an open source community,  much of which was not happy receiving HTML email formatted by Outlook
*** in particular my boss used an archaic email reader and simply could not read Outlook email easily
*** I like HTML Email, for features such as  text colors and highlighting, lists, and embedded bitmaps -  in particular I like being able to copy/paste formatted text between my email program and my web browser  and by document editor and ...

Overall  I found  Thunderbird usable by Outlook, once I had written a lot of commands.

However, as of mid-2021 I was eager to switch away from Thunderbird 
*  mainly because Thunderbird itself has way too many restrictions,  e.g. highlighting support sucks
*  but also because Thunderbird plug-ins and automation were significantly handicapped in the last several years
**  I am reluctant to write automation within Thunderbird (in JavaScript),  because Thunderbird has broken many plug-ins in the last few years.  any code I write is quite likely to become broken by Thunderbird changes.

Overall, niggling problems with Thunderbird just ground me down



