
=== FUD  about Sharing Speech Commands ===

I blush to admit that I suffer a bit of FUD about sharing my speech system. Actually, I suffer FUD about sharing any code, particularly code that shows configurations, what tools I am using, because any such exposure makes it easier for somebody to attack me.

I have FUD about admitting that I use AutoHotKey, since AutoHotKey is a huge potential source of security holes.   but I publicly admitted that I use AutoHotKey all over the place, so I need to get over that...

More particularly I have FUD  about telling people what speech commands I use.  not just because speech commands are powerful potential security holes like any scripting language, but also because they  can be invoked in a somewhat remote manner.  e.g. if I am browsing  the web or reading email on my phone at the same time as I have Dragon speech recognition active on a PC, there is a possibility that a video or audio tape might start playing spontaneously on entering a new page or email, and that video or audio tape might  be recognized as speech commands by the PC that is currently listening.    I believe I have also had problems  where playing a recording on my PC has been recognized as speech commands on that same PC.  plus of course many of us have had people walk into our offices and start talking.     this is mostly a concern with respect to accidents, but it is also potential deliberate security attack.

And then there is the lowest level:   I have FUD that I might accidentally have put something sensitive in some of my code repositories.  Of course I should not, but it can have happened.   [[https://www.knowbrainer.com/forums/forum/messageview.cfm?catid=4&threadid=35457 some people put passwords in their Dragon  custom words/vocabulary]]. I think that is a bad idea, I don't think I have ever done so, but I must admit I have been tempted... ( especially if I'm considering using DiceWare passwords).

Anyway, I should not be sharing my custom words ... except that at the moment my Dragon custom words are version controlled in the same repository as my Dragon/AutoHotKey speech commands.    I probably should stop doing that,  refactor my git repos, and not share my custom words...    but, more and more I am using speech commands to reduce combinatoric explosion of vocabulary, so in some sense custom words and speech commands are equivalent, and hence  not sharing one but sharing the other is inconsistent.

It would not be so bad if it were easy to  split my custom words into two sets, the totally public and the stuff that I want to keep private. Dragon does not  support that directly, but I could fairly easily create a workflow to do so. Ditto commands. I just haven't done so yet.

([[Wish: tag custom words  and speech commands with security/privacy labels]] -  a special case of  [[Wish:  fine grain versus coarse grain separation of security domains]].)

I contend that these are valid security concerns,  both in general and in specific for speech recognition.
I admit that  most of these should not be concerns, that I should be doing the right thing.
I am just not 100% certain that I am currently doing the right thing, and I am reluctant to do full sharing until I have checked.
i.e. I am probably safe, but I am not 100% sure.
Which is the definition of FUD - Fear Uncertainty and Doubt.


=== not yet  freestanding extractable ===

Actually not just embarrassed, but also I have not yet prepared many of the scripts to be freestanding  or easily extractable.  Since I have a lot of scripts I reuse a lot of code  via libraries  which I suffix .ahk-lib.   and then I have top-level scripts that #include the libraries.

===  nobody wants all of my stuff ===

Also I doubt that many other people here are interested in using all of my AutoHotKey tricks. For example I don't get anybody else seems to be interested in using my multi-click code that allows me to bind separate commands to double-click, single click click and hold, double-click and hold, triple click and hold etc.    So my scripts are unlikely  just work out  of the box for you.   

I have used quite a few of my personal libraries  in projects at my employer.  but of course no external project once after version control my completely personal library. So I've learned  to try to separate my code into modules that can be easily used individually by other projects. I just haven't done as much of this as I would like here. for that matter, get does not really support my really fine grain sharing.  [[git submodules suck]]

=== no automated test suite ===

I am also quite embarrassed that I don't have an automated test suite for these things.  I'm in the  middle of refactoring to use a proxy object almost everywhere that will permit such automated tests,  but it is a background task.

=== my git repository needs refactoring into sub repositories ===

I really should just share all of my scripts -  i.e. put them all on GitHub -  but some of them I'm just not quite ready to share yet.   In large part because  my scripts live in a very large personal repository  that contains stuff for many programs, not just AutoHotKey and Dragon.  I really should refactor my git repository  to provide separate  repositories for the Dragon/AutoHotKey stuff  and the generic AutoHotKey stuff that  the Dragon stuff uses.  but that will take some time.  (Don't let me start ranting about the limitations of [[git lacks partial clones and checkouts]] -   and if you think that git does provide partial checkouts please tell me how (but I hope you know what you're talking about because most people don't)).

===  not happy with GitHub ===

I am not at all happy with GitHub.

I am tempted to migrate to GitLab, since  GitLab has some features that I value that GitHub lacks, such as  what appears to be hierarchy in wikis.
I'm a little bit tempted to delay doing too much  GitHub sharing because I'm sure that I will have to do some refactoring if I do migrate to GitLab.

But I'm not totally happy with GitLab either. 

Of course I'm never happy with any programming tool.   I probably just need to start sharing more Dragon/AutoHotKey speech stuff, running into the limitations of GitLab and GitHub till I get frustrated enough that I either find something better or  have sufficient energy to fix the problems.
