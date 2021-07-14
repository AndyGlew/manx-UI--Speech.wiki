
Started writing this page  as  background to a question on EMACS StackExchange, https://emacs.stackexchange.com/questions/66652/wrap-all-emacs-key-bindings-override-command-loop.  Undoubtedly too verbose there,  so trying to adapt it here. TBD: as usual, try to make more freestanding


I am a long-time EMACS user. I would like to be able to use EMACS with speech recognition. [[Ironically]]  perhaps, since EMACS' keyboard bindings are  almost assuredly a large cause of the "computeritis" that has made it painful for me to type and mouse,  which is led me to use try to use speech recognition. 

IMHO speech recognition accuracy is good enough,  using speech recognition engines such as Dragon.  The problem big problem  with speech recognition is poor command  structure. A big obstacle to  a reasonable command interface for EMACS and other programs is  that these programs usually do not have a real command language that the speech engine can drive, but instead must be controlled via emulated keyboard and mouse events.

This problem is not specific to  EMACS, but is general to  creating speech command sets for many, many programs,  and in fact too much automation, e.g. scripting,  for programs that Only provide a [[WIMP user interface]].

   See  more generic discussions
   * [[Impediments to Automation for Speech Commands]]
   * [[Impediments to Automation]]

I run emacs  on Windows using cygwin. Currently emacs-w32 --  I'm not sure why I am not using emacs-w64,  I think I have done so in the past, and I have also used X installations of emacs.  but I think that my question might apply equally well if I were running emacs  remotely, e.g. windows/dragon-->tmux/ssh-->Linux/emacs. Or X, or ...

EMACS is not a so-called speech aware app. I.e. it does not use  Microsoft's SAPI  speech API.   Unlike Microsoft commands like Word the Dragon   speech recognition system  does not currently  and the ability to look at the content of a buffer you are editing in emacs, so that you can say things like "correct word".  emacs does not remember the pronunciation/sound associated with words that  have been dictated.

Yes,  EMACS is not a  speech aware app.  That is unfortunate,  but it also doesn't matter all that much.  As I said, speech recognition accuracy is good enough for my purposes.  Plus, some folks have hacks  that provide almost as much goodness for speech recognition for arbitrary text applications. I've been using it for more than a year.

But like I said, the big problem with speech is command structure.  and in many ways EMACS is actually better in this regard than putatively speech aware apps.

The big problem is that  Dragon speech recognition controls most programs by emulating keyboard and mouse events.  And it is often almost purely open loop.  So if the same keystroke does different things in different contexts, and my Dragon speech commands cannot distinguish those contexts, things can go badly wrong.

One nice thing about  EMACS is that I can nearly always have Dragon speech recognition emit/sendkey {Escape}X  some-command-name.   So I have much less problem with  specifying the command I want to run. Sure, that command may only run in certain contexts, but it's  a lot better than sending key sequences from the speech recognition program. Moreover, if I have written the emacs command I can  add checks that it is in a reasonable place.

I.e. when I am  using speech recognition  with EMACS  I frequently do not want to  use existing emacs  key-bindings. I want Dragon to send {Escape}X  some-command-name.

That mostly works with existing emacs packages. Most emacs key-bindings begin with some special key like {Escape} or C-X or C-C, and  then go on.  most ordinary printable characters are self insert many modes,  and when they are not self insert, e.g. in electric-C-mode, it is still located send the ordinary  keystroke.

There are some minor issues when Dragon insists on sending Unicode Or what should be printable  characters.  E.g. When I say "a at b dot c" wanting "a@b.c" emacs receives "abbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb.c" - the @-sign has bit 8 set,  and is interpreted as a repeat count.  there are ways to fix this.  I wouldn't mind a better way to fix this, but it is not my current problem.

The problem  that I have is when commands are bound to non-special keys. Ordinary printable keys.

In EMACS specifically the Gnus mail reader. Many Gnus key-bindings  local buffers such as the Groups buffer and Summary buffer  use a lot of unmodified keys. E.g. https://www.gnu.org/software/emacs/refcards/pdf/gnus-refcard.pdf

The problem is that, although speech recognition is normally good enough, it occasionally makes errors.  and I like to run in what is called Dragon "normal" mode,  where speech commands and ordinary dictation are intermixed. Where I don't need to say  COMMAND MODE ON or  DICTATION MODE ON.   The most annoying problem happens when what I say *should*  be recognize as a command ( where my code will emit/sendkey a M-x command-name),  but is actually recognized as text and sent to emacs as such.

When the ordinary printable text is self inserting,  that is not too bad, I can just undo it

But when the ordinary printable text is interpreted as emacs key-bindings, really bad things can happen.  E.g. in Gnus' MIME operations from the Article-Buffer (reading), lowercase "d"  deletes an object.  OK, I can undo that, sometimes it's a real pain to figure out what is happened. And even just changing the view,  the buffer I am looking at, etc. can be really painful.  and such view changes less often  and be undone.

THEREFORE  I would like to completely disable any Gnus  key-binding that  starts with an ordinary printable unmodified key.   I would like to have to type something like hyper to get such a legacy key-binding. For the most part in EMACS  I am happy to use existing key-bindings that  start with a special/modified key.   So this would  correspond to my wrapping mode (W-1),  only overriding or wrapping certain key-bindings.  Although  when I am only  using speech recognition, it would be even safer if the only key-bindings supported were M-X and C-G,  i.e. my wrapping mode (W0).  but other times,  when my hands are feeling, I am quite happy to stop using speech and just use ordinary key-bindings. Hence (W+1).  

Note that this is not just an Emacs problem and probably not just a Gnus mail reader problem.   e.g. the evil-mode VI  package in emacs uses unmodified commands, because VI is highly mode based.  in fact, my most recent attempts to do this sort of wrapping involves looking at evil-mode,   but I am  afraid that I got lost.

And it is certainly not just an Emacs problem.   E.g. have thisroblem in spades in Thunderbird.  Thunderbird has a highly context-sensitive  key-binding system.  the same letter like "A"  will do completely different things depending  on which windowpane is active.  the problem was so bad that I created an AutoHotKey script that simply disabled all unmodified letters  in the main Thunderbird message reading window. Fortunately there are alt and control key sequences  equivalent to the unmodified keyboard commands.

But I'm really interested in using  the Gnus mail reader inside EMACS versus Thunderbird.  having my speech commands control emacs via M-X  command-names is so much better than sending key sequences.

SUMMARY: I hope I have explained my motivation sufficiently well above.  I definitely want to be able to override or disable all key bindings that begin with an unmodified printable letter or number. But I want to be able to access these all via prefix. I want to be able to disable that overriding. And I want to do this in such a way that I can continue loading new packages that define their own keys and key maps and bindings, without having to be modified.
