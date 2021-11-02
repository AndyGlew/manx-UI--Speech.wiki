
<< embarrassment, but also vindication>>


I was hoping that what I thought  would be a better fix  for the emacs @ repeat count problem would come along -  but that has not happened, so I finally gave in and use MDL's  https://github.com/mdbridge/bit-bucket/blob/master/GPL/elisp/dragon.el -  prompted by  my switch  reading email in emacs rather than Outlook  or Thunderbird.


First, I was wrong: MDL's code  is fairly generic,  not Dragon specific, and allows emacs to handle any Windows numeric unicode sequence.  That's good.   So I feel better about using it,  and a bit embarrassed that I complained so much.  


In the rest of this post I admit  that I was wrong, with apologies, but I also mention the changes I needed to make to MDL's code in order to make it work on my system,  and explain why I still feel that this is a Dragon bug,  in the handling of the ASCII @ character.  Moreover, I believe I just realized that putting this in emacs was the wrong place, I should probably put it in AutoHotKey.



---+ TL;DR


---++   I was wrong guessing it was the meta-bit


I was wrong in my diagnosis:  Dragon does not set the meta bit on @, but instead it emits the Windows numeric unicode sequence alt-064.  
  

Comments in Mark's code says  "Dragon attempts to insert non-ASCII characters (e.g., accented letters) using Window's hold down alt key and press 4 numeric keypad digits method".  I would have no complaints if that were all ---  but it very clearly uses  this technique to insert ordinary ASCII @ at sign. AFAICT this is the only printable ASCII character that this done for.


Minor: AFAICT  Dragon only emits three numeric keypad digits for @.


---++  This really is a Dragon bug


IMHO it is just plain wrong that Dragon cannot emit and ordinary ASCII @-at-sign


It is arguably good that Dragon uses the alt+number  mechanism to enter non-ASCII unicode. 


However, in my own AutoHotKey scripts I don't need to do that at all, I just send the numeric character code, 
e.g. my speech command "unicode theta" --> "θ". (I could do this as custom words, but doing it  as commands makes it easier to have a lot of different ways to say the same unicode symbols, At the cost of the delay in invoking a command rather than just dictating continuously. If I start doing more mathematics  I might create some faster custom words)


But perhaps  some apps are not ready to accept  non-ASCII unicode input.


---++ MDL's Dragon.el   did not work for me out-of-the-box 


I am using emacs-Win32.exe on both cygwin32 and cygwin64.  Cygwin package emacs-w32 uses the windows GUI. I have not tried it with the X Windows or console  emacs/cygwin packages.


I needed to make the following changes:


---+++ Endianness or (read-event)  ordering 


MDL's code  does three successive (read-events) into k1/k2/k3  respectively, 
and interprets that as a decimal number 100*k1 + 10*k2 + k3
whereas on my system  I needed to do 100*k3 + 10*k1 + k2.


I conjecture that this is some sort of endianness issue.   neither big nor little endian, but mixed endian,  the sort of thing  that folks dealing with x86 strings are familiar with.  perhaps arising because Cygwin package emacs-w32 uses the windows GUI. IMHO this is  in misfeature if not a bug in the emacs port.


---++  characters swallowed


Once the endianness problem was fixed,  the following problem remained:  


First, if I uttered an @-at-sign "@"  in isolation, it hung until I  uttered or entered  another keyboard or mouse event.  Not pleasant.   this was fixed by providing a timeout to (read-event)


Second, if I said "a@xyz.com"  I would get "a@yz.com",  i.e. the first letter/keyboard event after the @-at-sign was swallowed.  I have a kluge that mostly works, involving 
    + (if (input-pending-p)
    +      (setq unread-command-events (push last-input-event unread-command-events)))
IMHO this is absolutely horrible -  note that the last-input-event  contains a character that was not read by (read-event).
It mostly works but it is not reliable,  and is actually sensitive to the (read-event) timeout.


Again I conjecture that this is  an issue with the emacs-Win32.exe port,  using the Windows GUI  directly rather than going through cygwin/X


---++ Diffs

I mark by ...  some places of elision.

    -(defunmdl-handle-alt(prompt)
    ...
    -  (let((k1 (mdl-get-digit (read-event)))
    -	(k2 (mdl-get-digit (read-event)))
    -	(k3 (mdl-get-digit (read-event))))
    -    (vector(mdl-convert-Windows-1252-to-Unicode (+(*k1 100) (*k2 10) k3)))))

    +(defun mdl-handle-alt  (prompt)
    ...
    +  (let* ( (timeout 0.1)
    +	  (k1 (mdl-get-digit (read-event nil nil timeout)))
    +	  (k2 (mdl-get-digit (read-event nil nil timeout)))
    +	  (k3 (mdl-get-digit (read-event nil nil timeout)))
    +	  ;; FIXED BUG:  the event after the @  is swallowed: "123@net" --> 123@et <== the "n"  is missing
    +	  ;;    although the kluge below  makes it work for an @at-sign in isolation 
    +          ;;    as well as custom words like foo@bar.net
    +	  ;; Pseudo-fix: changing the timeout from 0.01 to 0.1 makes it more reliable a@xyz.c but it still sometimes fails
    +	  (code (+ (* k3 100) (* k1 10) k2))
    +	  ;;(code (+ (* k1 100) (* k2 10) k3))
    +	  (retval (vector (mdl-convert-Windows-1252-to-Unicode code)))
    +	  )
    ...
    +    ;; The three read-events swallow the next event,  eg foo@ar.net <--  missing B
    +    ;; therefore we unread -  if there was  in next event to be swallowed
    +    ;; note:  this is very klugey, we haven't done the  read-event but the value is in last-input-event
    +    (if (input-pending-p)
    +      (setq unread-command-events (push last-input-event unread-command-events)))
    +    ;;OLD: (vector (mdl-convert-Windows-1252-to-Unicode (+ (* k1 100) (* k2 10) k3)))
    +    ;;NOW: (vector (mdl-convert-Windows-1252-to-Unicode (+ (* k3 100) (* k1 10) k2)))
    +    retval
    +  ))


 I am happy to provide  my full diffs to MDL,  but as you can see above I have added what many people would call "gratuitous changes" such as comments noting the bugs,  as well as  assigning names to some intermediate variables -  stuff that I did during debugging.


also, I have *not*  added if statements to invoke my mixed endian and "event swallowing" code .    I have not yet tested it with any systems that  work with the original code.   I conjecture that emacs-Win32.exe uses the mixed end,  while X Windows and/or the console  executable might not. But it might also be a cygwin versus Linux issue.   I no longer have the disk space to run both Windows/cygwin and Linux on my main machine, and have not yet bothered to run it on a different machine.  I also blush to admit that I have no automated test for this :-(.



---+ MDL's code only works for emacs. The same problem occurs in other applications. 


E.g. for some reason, it occurred just now inputting into this text box.  it is not consistently repeatable, but it occurred again while I was entering this post:  when I said "the at sign"  expecting "the@"  instead I got "the♦",  i.e. the black diamond ♦  instead of the @-at-sign.   …   no, wait, and one note I get the red diamond…


Since Dragon uses this alt-numeric-code for many non-ASCII unicode letters as well as  ASCII @-at-sign, IMHO  it would probably be better to put this fix in a place like AutoHotKey where it can be deployed not just to emacs, but also to  things like this web browser.


I suppose that is a TBD item for me, in my copious free time.  


---+ Minor: MDL's alt+numpad code is generic, not Dragon specific


I would refactor it out of Dragon.el into something like emacs-windows-alt+numbers-unicode.el.


But as I mention above this really should be AutoHotKey and not emacs code.


---+  simpler and more reliable: "<M-kp-0><M-kp-6><M-kp-4>" --> "@" 

Gosh Darn!:

Rather than spending the time to get make MDL's code to convert Alt+Number sequences to unicode work on my system,

I should have just done a 3-event define-key mapping to @

(define-key input-decode-map (kbd "<M-kp-0><M-kp-6><M-kp-4>") "@")

and turned off the alt/meta mapping.

Much less work, and more reliable.

 
I give up the generic Alt+Number sequences --  but I never do those anyway because  is quite hard to type those key sequences on my laptop keyboard. Plus, I don't really ever need to type them because I have speech commands like "unicode theta" --> θ. 

 

---+ Handling more Dragon  non-ASCII unicode special characters 1xx 2xx ...

It is probably more regrettable that I give up Dragon's other Non-ASCII unicode special characters like "A accent acute" -->  Á or "copyright sign" --> © ---  giving them up that is in emacs.    not insuperable because I have my unicode command.

 

Anyway,  the existing Dragon.el  did not handle commands like "A accent acute" -->  Á,  unicode decimal 197, since M-kp-1 was not being intercepted easy fix, (define-key input-decode-map [M-kp-1] 'mdl-handle-alt) in mdl-handle-alt.

 

But it turned out that the mixed endian code was only needed for @-at-sign unicode decimal 064, and the original   big endian  event string is needed for the non-ASCII unicode special characters emitted by Dragon.  Giving: 

in mdl-handle-alt

    -   (code (+ (* k3 100) (* k1 10) k2))
    -   ;;(code (+ (* k1 100) (* k2 10) k3))
    +   (code (if (and (= k1 6) (= k2 4) (= k3 0))
    +        (+ (* k3 100) (* k1 10) k2)  ; or just decimal 064, or "@"
    +        (+ (* k1 100) (* k2 10) k3)))
        (retval (vector (mdl-convert-Windows-1252-to-Unicode code)))

 

This gives me all of the Dragon generated non-ASCII unicode special characters that I've  tried so far:

(define-key input-decode-map [M-kp-1] 'mdl-handle-alt)
   A accent grave -->  À
   copyright symbol --> ©

and so on

 

curiously I do not need to intercept [M-kp-2] etc to get unicode characters 2xx  working in GNU EMACS.  I wonder why not.

 

I have only tried a few 1xx, and 2xx  special characters.

 

Q:  does anyone have a comprehensive list of all of the names for special characters the Dragon uses? They are not the same as the unicode names...   I am sure that most of them are in the vocabulary editor, but I really don't want to have to scroll through the list. And I can't save them all to a text file to grep.

 

I may have to look up how to type the windows alt+number keys on my laptop keyboard.  or provide Dragon/AutoHotKey commands to emit the alt+numpad sequences...  which I don't otherwise need, because I already have speech commands generate the unicode names. But for testing. 

 

It is possible to get the best of both worlds, the hardwired 

(define-key input-decode-map (kbd "<M-kp-0><M-kp-6><M-kp-4>") "@")

to avoid the mixed endian kluge and the unread kluge

-  that I'm too lazy to  code that at the moment



---+ Possible action items  or copious free time

*  AutoHotKey code Who performed this alt + numbers --> Unicode conversion for apps that need it, like emacs, and some web apps ( I'm not sure exactly what)

**  low priority, since MDL's Dragon.el is sufficient for my emacs needs. Might be nice for some web browser/pages

* Determine if  emacs-Win32.exe (read-event)  is broken?

** Seems odd,  since emacs depends  on stuff like this.   
** Compare to  emacs on Linux ...

---+ See Also

[[Make Emacs accept Dragon's non-ASCII unicode special characters]]