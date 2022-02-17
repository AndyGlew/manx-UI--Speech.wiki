KB forum thread- scripting outside Dragon basic

I was going to let this pass, since the OP seemed to be mostly interested in editing Dragon Basic scripting externally in a text editor, Edgar showing how to include Dragon Basic via '#Uses, but since Edgar and others mentioned AutoHotKey, I might as well chime in:


I use the technique that Edgar mentioned, doing nearly all of my code in AutoHotKey, with stub scripts inside the Dragon Command Browser that look like Edgar's 

	• Dragon command 
		○ name: PUFF <dictation> 
		○ code: ShellExecute "Z:\StatementConstrucor\StatementConstructors.exe" & " " & _Arg1, 10

As Edgar points out you can ShellExecute code written in, interpreted and/or compiled in any language, C#, AutoIt, AutoHotKey, Python, Perl …  

I mostly use AutoHotKey, interpreted. I use AHK because I share quite a bit of code between my Dragon-AHK speech commands and ordinary AutoHotKey keyboard/mouse/menu automation. If somebody could show me how to do the equivalent of AutoHotKey keyboard/mouse/menu stuff in C# or Python I would gladly switch to that. I interpret because I haven't needed the extra performance boost from compilation yet -- and interpreting makes the code/use loop  quick and easy.

My approach differs in minor ways structurally, beyond just AutoHotKey. 
	• obviously my commands are in different locations than editors
	• it is nice for the stub handle newline and newparagraph inside the dictation, avoid confusing error messages
I use Multiple prefixes and Dragon command stubs to improve recognition. 
	• e.g. Dragon command: <my_prefix> <dictation> 
		○ ShellExecute   "Catch-All-AutoHotKey-script-for-Dragon.ahk  " & ListVar1 & " " & ListVar2,7  ' 7=default window size not active
	• But all of these stubs are trivial, boilerplate, using lists to expose problematic misrecognitions to Dragon
	 <my_prefix> <general_no_dictation_spcmds>
		○ list <general_no_dictation_spcmds> = ad hoc, end line,  unindent, archive, archive to here, …
	 <my_prefix> <general_dictation_spcmds> <dictation>
		○ list <general_dictation_spcmds> = copy, unindent, run_or_search, window, …
		○ I don't need to manually add these at all, certainly not when I write the initial code
		○ in fact, I didn't use any such extra stubs for many months after I started using Dragon-AHK in this way

Because I use GNU EMACS a lot I use a few more Special Prefixes and Dragon commands for EMACS.

---+++ Parsing using regular expressions in AutoHotKey

As for how my  Catch-All-AutoHotKey-script-for-Dragon.ahk, I blush to admit that it really is just a pile of regular expressions. for example, here are 2 commands I added last night when I was shopping for a better mattress:

	chrome_generic.simple( { keys: "{Click Right}w"
	,        regex: [,   "(open|link|open link)under mouse)? in (new|YOU) window" } )
	chrome_generic.simple( { keys: "{Click Right}e", regex: "copy link( address)?( under mouse)?" } )

and some others
	onenote.simple( { keys: "^g"
	,	regex: [ "Notebooks?( (Menu|Picker|Chooser|Switcher|List))?"
	,                "(Pick|Choose|Switch) Notebooks?"	] } )
	
Parameters recognized using standard regular expression named capture groups
and I provided a bit of special handling for numeric values
	onenote.simple( { replace: "^g{Up 100}{down #{${num}}}{up 1}{enter}"
	,	regex: [  "(?P<num>#{})(st|nd|rd|th) Notebooks?(( (then|and))? go)"
	,         	  "Notebook number (?P<num>#{}}(( (then|and))? go)"	] } )
where #{} is expanded to handle "one" as well as 1, depending on your Dragon autoformat settings.

Vocola has a nice syntax for mapping input arguments to output values, which I quite like, but my approach of allowing user-defined functions allows me to do things like map HTML color names to RGB codes - yes, I support hundreds of color names.

"chrome_generic" and "onenote" above are AutoHotKey objects which is attached the recognition context - starts off with Dragon context sensitivity app/window, but it can be considerably more powerful, e.g. depending upon what control the mouse is hovering over.

And methods like onenote.simple(…) accumulate the regular expressions and their actions in a data structure, that is traversed when the script is invoked.

I'm a little bit embarrassed by this because all programmers are supposed to know that regular expressions are slow and unmaintainable. 

The slow part is actually a fallacy, you can traverse regular expressions that consist of NC characters or NW words in linear time O(NC) or O(NW), assuming memory is O(1) cost.  I written such code before, I expected that I would have to rewrite it for my Dragon-AHK speech command system, but I have not yet had to.

Probably a bigger embarrassment is that I rebuild this entire data structure every time I invoke my Catch-All-AutoHotKey-script-for-Dragon.ahk.   If instead I sent a message to a persistent AutoHotKey script that overhead would be avoided.  but again, I haven't needed to do it yet.

I do tend to agree that regular expressions can be hard to maintain. My approach of having multiple sets of parallel regular expressions, for different commands, possibly multiple sets for the same command
	 [ "(Primary|Main) Notebooks?( (and|then|than) go)?",  "Main[e]? Notebooks?"	] 
allows you to use very simple regular expressions when you want
e.g. could use separate regular expressions
	Primary Notebook
	Primary Notebook then go
	Main Notebook
	Main Notebook then go
but regular expression alternatives like (Primary|Main) make the code smaller, as long as you don't used to often. And things like optional s? and e? are very convenient in handling misrecognitions, like when Dragon hears "Maine Notebooks?" instead of "Main Notebook".  

I have a lot of trouble remembering particular speech command syntax.  I like allowing the user, i.e. myself, to other things in many different ways. Regular expressions give me that.

I expect that I will eventually tweak the regular expression syntax, since whitespace handling becomes a bit annoying. 
	• e.g. now I have to say "foo( (bar|bazz))?", and I think I could just get away with saying "foo (bar|bazz)?". Speech recognition tends to operate in whole words rather than characters.
	• I would also like a nicer way to say words in any order, "foo", "bar", "foo bar", "bar foo", which is a bit of a pain to say in regular expressions.

Some programmers will look down their nose because I'm not using a grammar like Yacc or Bison.  Although if you think about it my sets of parallel regular expressions are a grammar, just very flattened, in a distributed format that makes it very easy to add arbitrary commands, without having to edit a grammar in a single centralized place.







---+ DETAIL

---++ Multiple prefixes and Dragon command stubs to improve recognition

For example I no longer use just the prefix "PUFF", but instead have several lists of supported prefixes:
	• Dragon list: <my_prefix>
		○ values: Draco, Drago, Poof, Puff, Smog
	• Dragon list: <my-emacs-prefix>
		○ values: E-do, Emu, Emacs, escape X, execute extended command, helm-M-x, meta X
	• Dragon list: <my-emacs-modifier-keys>
		○ values: alt, escape, meta

There is the original master command
	• Dragon command: <my_prefix> <dictation> 
		○ ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2,7  ' 7=default window size not active
(For clarity where I have omitted some details such as locating the AutoHotKey script, and eliminating linebreaks inside ListVar2. The ahk_script has a long ugly name, something like Catch-All-AutoHotKey-script-for-Dragon.ahk.)

Similar commands for emacs:
	• Dragon command: <my_emacs_prefix>
		○ ShellExecute  ahk_script & " " & ListVar1
	• Dragon command: <my_emacs_prefix> <dictation>
		○ ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
	• Dragon command: <my-emacs test modifier-keys>
		○ ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
all of which have are marked application context specific "Gnu Emacs…" in the Dragon basic template

and in addition I have specializing versions of the above
	• Dragon command: <my_prefix> <general_no_dictation_spcmds>
		○ list <general_no_dictation_spcmds> = ad hoc, end line,  unindent, …
		○ code: ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
	• Dragon command: <my_prefix> unindent <dictation>
		○ code: ShellExecute  ahk_script & " " & ListVar1 & " " unindent & " " & ListVar2
	• generically: <my_prefix> <general_dictation_spcmds> <dictation>

EXPLANATION:

Need both forms of Dragon commands  `PREFIX' and `PREFIX <dictation>' if the command has a no argument default form as well as a form with an argument.

Forms like `PREFIX end line' are not necessary, since they can be handled by `PREFIX <dictation>', but exposing the argument "end line" Dragon improves recognition accuracy. Without it I was frequently getting `PREFIX and line'.  
	• I only add such forms when the misrecognitions become annoying, 
	• usually only add extra words to lists like `PREFIX <general_no_dictation_spcmds>' and `PREFIX <general_spcmds> <dictation>'

I have multiple PREFIXES like  <my_prefix> = Draco, Drago, Poof, Puff, Smog
	• legacy: I started with PUFF ( which I found amusing - "Puff the Magic Dragon")
	• but PUFF as recognition problems, is often filtered out as windscreen noise
	• hence I played around with alternative prefixes, currently mainly DRACO
	• but is convenient to have alternatives been for some reason Dragon decides to misrecognize a prefix
	
for the most part I use the same prefix DRACO for all applications that I control using speech

But for me GNU EMACS is a special case.  I'll go into that below. briefly, I have  Special Prefixes and Dragon command stubs for emacs, that use Dragon application and window context sensitivity. It might be worthwhile doing this for any application that you or I use a lot --- but on the other hand there is a lot of value in consistency.




---++ Special Prefixes and Dragon command stubs for EMACS

Because I live in emacs, I have added special speech command support in the form of multiple prefixes and multiple Dragon command stubs.

I memorized many of the key sequences years ago
	• e.g.
		○ "escape /" --> to do completion (e.g. dabbrev dynamic abbreviations).
		○ "escape 42 ;" --> to get 42 semicolons
so I have 
	• Dragon command: <my-emacs test modifier-keys>
		○ ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
	•  <my-emacs test modifier-keys> = alt, escape, meta
	• obviously emacs windows only.
that matter I also have key sequences like ^c^c and ^x# memorized, but adding "control …" to this prefix caused me to get tongue-tiedso I backed it out. There are other ways of between the same thing
		
but it is better not have to recite actual key sequences.
	• Dragon command: <my_emacs_prefix>
		○ ShellExecute  ahk_script & " " & ListVar1
	• Dragon command: <my_emacs_prefix> <dictation>
		○ ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
all of which have are marked application context specific "Gnu Emacs…" in the Dragon basic template

In addition I have specializing versions of the above
	• Dragon command: <my_prefix> <general_no_dictation_spcmds>
		○ list <general_no_dictation_spcmds> = ad hoc, end line,  unindent, …
		○ code: ShellExecute  ahk_script & " " & ListVar1 & " " & ListVar2
	• Dragon command: <my_prefix> unindent <dictation>
		○ code: ShellExecute  ahk_script & " " & ListVar1 & " " unindent & " " & ListVar2

---++ fuzzy narrowing & completion or emacs speech commands

Most important, emacs can be controlled not just by mouse and keyboard hotkeys and shortcuts and accelerators, but also by commands with fairly arbitrary human friendly names written in a real programming language (eLisp).  With a standard protocol for passing interactive command line arguments. For that matter, I can have my Dragon-AHK script eval actual LISP code, not just the command name.  I don't even need to write Dragon-AHK code to execute these - I just Send/SendKeys the equivalent of {escape}{X} <dictation> {enter}.  If I'm willing to dictate command names with hyphens in them, I don't need anything…  

But I don't like saying "foo hyphen bar", so I find it convenient to have a 1st piece of emacs code do things like replace white space by dashes, e.g. "kill buffer" --> "kill-buffer". 

Furthermore there are emacs packages that allow you to specify commands in a fuzzy manner 
	• e.g. I can say "helm-M-x fill paragraph" or "helm-M-x paragraph fill"
		○ and the Helm package will give me a list of possible commands such as `fill-paragraph' - usually I accept the 1st option
		○ annoyingly, Dragon gave me "paragraph Phil" …  TBD I will extend the fuzzy matching to handle things like fill/Phil. Homophone handling is so much nicer when the computer asks you what you meant rather than guessing according to Dragon's HMM statistics. fuzzy matching rather than exact recognition!!! I learned this for handwriting recognition ages ago, and it applies to speech recognition just as much.

Members of the list  <my-emacs-prefix> are just different ways of invoking such emacs commands
	○ `escape X' and  `meta X' are the standard emacs key-bindings for this that I have hardwired in my head
	○ execute-extended-command is the name of the emacs command that actually executes these other emacs commands
		○ e.g. enlist code you can actually do (execute extended command "fill-paragraph"), equivalent to typing it at the keyboard
	○ helm-M-x is a popular package that does things like fuzzy matching
		○ and I'm trying it out of the moment
	○ `E-do' and `Emu' are prefixes that invoke my own completion code - not as sophisticated as helm, but doing some things that helm doesn't do
		○ 2 different ways, one that asks for confirmation, the other which just does it, e.g. when I am confident that I'll get the right thing from the fuzzy search
		○ also, shorter than uttering the other prefixes
		○ for a while I was using the prefix "E", e.g. "E go to line 24", but that led to too many problems.
			§ I'm thinking about using prefix "Ego" for the common case of moving around in a file/buffer being edited
				□ "ego line 24"
				□ "ego end of line"
				□ "ego top of file"
			
			
		

