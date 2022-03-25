

=  Dragon Mike on/off using hotkeys versus COM object =

Here I present two different ways of turning the Dragon microphone on or off:
*  older: using Dragon's hotkeys
*  newer: using Dragon's COM objects

Using Dragon hotkeys to turn the microphone on and off is suboptimal,
because it can fail if the user has defined different Dragon hotkeys.

Unfortunately, I found that using Dragon's COM objects  suffered stalls and hangs and deadlocks unless the code was organized in a way that I have not yet back ported to the old code.

If anybody wants to try this approach I would just use the hotkeys
approach for now. See [[#Old-Code-to-turn-Dragon-microphone-on-and-off--using-Dragon-hotkeys]]

But if anyone wants to do the right thing and use the COM object
approach, and can avoid the hangs installs less painfully than I did,
I'd love to use your code!

==  more detail ==

The first  approach [[#Old-Code-to-turn-Dragon-microphone-on-and-off--using-Dragon-hotkeys]]
was my very first try, is very old, and should no
longer be used - or at least  should no longer be used if the COM object
approach is reliable, and if I'm willing to spend the time to
rewrite my existing microphone on/off code.

The second  approach [[#Newer-Code-to-turn-Dragon-mic-on/off-using-COM-object-calls]]
Dragon microphone off via a timeout - as opposed to using the standard
Dragon mechanism that sends Dragon to sleep after a timeout.
Since
Dragon "go to sleep" often has stalls.

See KnowBrainer forum thread
<A href="https://www.knowbrainer.com/forums/forum/messageview.cfm?catid=4&threadid=34226">Has anyone written a timeout command to turn the Dragon mic off?</a>

The code to turn the microphone  off really only needs to be

   DgnEngine:= ComObjCreate("Dragon.DgnEngineControl")
   DgnEngine.Register(0)
   DgnMicBtn.MicState := dgnmicOff

and similarly for microphone on.

However,  my COM object code also suffered stalls when used in the obvious way.
Not as many stalls as Dragon  "go to sleep", but nevertheless enough to be annoying.
I added a lot of error handling code,  a lot of try catch because I found many many Dragon hangs  and stalls  around here.

Ultimately I resorted to running the timer in a persistent AutoHotKey
process which invoked a new transient AutoHotKey script/process to
turn the microphone off.  Even this occasionally stalls, but for the
most part if the transient script stalls it will be killed and
restarted the next time the timer tries to run it.  (but even this
occasionally stalls...)


=== DgnMicStateConstants_* constants ===

The constants  come from below ...  which is yet another place that needs a refactor cleanup.

        global
        dgnmicDisabled  := 0    ;%DgnMicStateConstants_dgnmicDisabled   = 0
        dgnmicOff       := 1    ;%DgnMicStateConstants_dgnmicOff        = 1
        dgnmicOn        := 2    ;%DgnMicStateConstants_dgnmicOn         = 2
        dgnmicSleeping  := 3    ;%DgnMicStateConstants_dgnmicSleeping   = 3
        dgnmicPause     := 4    ;%DgnMicStateConstants_dgnmicPause      = 4
        dgnmicResume    := 5    ;%DgnMicStateConstants_dgnmicResume     = 5

if you are coding in Dragon Basic you can simply import the library,
but as far as I know I needed to add  the  constants to AutoHotKey myself


If the COM object code to turn the Dragon microphone on/off never or
almost never stalled I would rewrite Turn_Dragon_mic_OFF/ON above
which I have bound to trackball events and AutoHotKey menu items to
use it.  But I'm not in a hurry to do so since restructuring my code
to use the BKM of doing COM object manipulation in a transient process
will produce a lot of diffs - and what I have is working for my setup
right now.





== Old Code to turn Dragon microphone on and off  using Dragon hotkeys ==

This set of functions was my very first try, very old, and should no
longer be used - or at least good no longer be used if the COM object
approach is reliable, and if I'm willing to spend the time to
rearrange my existing microphone on/off code.

It uses Dragon hotkeys to control the microphone.

My Dragon hotkey settings for these are
*  microphone on/off  (toggle) <-- {Ctrl+Alt+Shift+F12}
*  press-to-talk  <-- {F11}

I changed  these away from the standard settings because of  hotkey conflicts.

Note that it is quite pleasant that a press-to-talk key can also be
used as a turn the microphone off unconditionally key.


The actual key-bindings call the functions below.  I like having
Dragon tell me whether the microphone is on or off. "supposedly
on/off" because the microphone will not actually be on or off if
Dragon is not running or if the Dragon hockey settings are not set up
correctly, as happens when you are starting a new profile, and I do
not bother here to check the microphone is on or off because calling
the COM object has occasionally cause Dragon to hang.


   verbose_Turn_Dragon_mic_ON()
   {
	   Turn_Dragon_mic_ON()
	   ;;my_speak("Dragon microphone should be on")
	   my_speak("mic on for dragon supposedly")
	   return "OK"
   }

   verbose_Turn_Dragon_mic_OFF()
   {
	   Turn_Dragon_mic_OFF()
	   ;;my_speak("Dragon microphone should be off")
	   my_speak("mic off for dragon supposedly")
	   return "OK"
   }

   Turn_Dragon_mic_ON()
   {
	   local
	   sleeptime := 50
	   sleep %sleeptime%
	   critical on
	   ;; Unconditionally turn the Dragon microphone on
	   ;; KLUGE: toggling PTT  to ensure off
	   ;;        and then using the toggle to turn on
	   ;; TBD: I wish there was a cleaner way to do this
	   if(1)
	   {
		   Send_PTT_up()
		   sleep %sleeptime%
		   Send_PTT_down()
		   sleep %sleeptime%
		   Send_PTT_up()
	   }
	   sleep 300
	   Send_Dragon_mic_on_off_toggle()
	   critical off

   }

   Turn_Dragon_mic_OFF()
   {
	   local
	   sleeptime := 50
	   ;; Unconditionally turn the Dragon microphone on
	   ;; KLUGE: toggling PTT  to ensure off
	   ;; TBD:  I wish there was a cleaner way to do this
	   Send_PTT_up()
	   sleep,%sleeptime%
	   Send_PTT_down()
	   sleep,%sleeptime%
	   Send_PTT_up()
	   sleep,%sleeptime%
   }


    Send_Dragon_mic_on_off_toggle()
    {
	    Send,+^!{F12}
	    ;;msgbox,sending F12 to Turn Dragon mic ON
    }
    Send_PTT_down()
    {
	    Send,{F11 down}
    }
    Send_PTT_up()
    {
	    Send,{F11 up}
    }


== Newer Code to turn Dragon mic on/off using COM object calls ==

Using Dragon hotkeys to turn the microphone on and off is suboptimal,
because it can fail if the user has defined different Dragon hotkeys.

I wrote the code snippets below as part of and mechanism to turn the
Dragon microphone off via a timeout - as opposed to using the standard
Dragon mechanism that sends Dragon to sleep after a timeout.  since
Dragon "go to sleep" often has stalls.

The code snippets below can be even further condensed to,  turn the microphone off

   DgnEngine:= ComObjCreate("Dragon.DgnEngineControl")
   DgnEngine.Register(0)
   DgnMicBtn.MicState := dgnmicOff

but there is a lot of error handling code because I found many many
Dragon hangs and stalls around here.

Ultimately I  resorted to running the timer  in a persistent AutoHotKey process
which invoked  a new transient AutoHotKey script/process to turn the microphone off.
Even this occasionally stalls, but for the most part if the transient script stalls
it will be killed and restarted the next time the timer tries to run it.
(but even this occasionally stalls...)

See [[#conjectures-about-stalls-and-hangs-and-deadlocks]]

==  painful COM object code using lots of error handling ==

I actually don't really need the error handling with my current
approach that splits the command into a persistent and nonpersistent
script.  but I'm leaving it in because I would really like to avoid
having to do that split.



   Turn_Mic_Off_If_Asleep()
   {
	   local
	   global DgnMicBtn
	   global dgnmicSleeping
	   global dgnmicOff


	   log_Mic_stuff("start: Turn_Mic_Off_If_Asleep")

	   if( ! WinExist("ahk_exe dragonbar.exe") )
	   {
		   log_Mic_stuff("DragonBar  window does not exist")
		   return
	   }

	   try {
		   open_DgnMicBtn_MicBtn()
	   }
	   catch e {
		   emsg := "caught error try'ing to open_DgnMicBtn_MicBtn`n" . "`t" . exception_msg(e)
		   log_Mic_stuff(emsg)
		   throw emsg
	   }

	   try {
		   local state := DgnMicBtn.MicState
		   log_Mic_stuff("DgnMicBtn.MicState: " . state . " " . dgnMicState_to_string(state) )
		   if (state == dgnmicSleeping)
		   {
			   try {
				   DgnMicBtn.MicState := dgnmicOff
			   }
			   catch e {
				   emsg := "caught error try'ing to turn sleeping mic off`n" . "`t" . exception_msg(e)
				   log_Mic_stuff(emsg)
				   throw emsg
			   }
			   log_Mic_stuff("Mic sleeping --> off")
			   ;;tooltip,% "MicState=sleeping => turn off: " . DgnMicBtn.MicState
		   }
	   }
	   catch e {
		   emsg := "caught error after mic state check:`n"
		   . "`t" . "DgnMicBtn.MicState: " . state . " " . dgnMicState_to_string(state)
		   . "`t" . exception_msg(e)

		   log_Mic_stuff(emsg)
		   throw emsg
	   }
	   log_Mic_stuff("end: Turn_Mic_Off_If_Asleep")

	   ;; ^^^ Not trying to clean up any errors
	   ;; vvv let caller clean up errors
	   ;;;vvv or simply exit the app and rely on OS

	   return

   }


   open_DgnMicBtn_MicBtn()
   {
	   local
	   global DgnEngine
	   global DgnMicBtn

	   log_Mic_stuff("start: open_DgnMicBtn_MicBtn")
	   try
	   {

		   if( ! WinExist("ahk_exe dragonbar.exe") )
		   {
			   emsg := "DragonBar not found - throwing..."
			   log_Mic_stuff(emsg)
			   throw emsg
			   return
		   }

		   try {
			   log_Mic_stuff("trying DgnEngine := ComObjCreate(Dragon.DgnEngineControl)")
			   DgnEngine:= ComObjCreate("Dragon.DgnEngineControl")
			   if( DgnEngine == "" )
			   {
				   emsg := "ERROR: ComObjCreate DgnEngine=Dragon.DragonEngineControl: empty string"
				   log_Mic_stuff(emsg)
				   throw emsg
			   }
			   if( ! IsObject(DgnEngine) )
			   {
				   emsg := "ERROR: ComObjCreate DgnEngine=Dragon.DragonEngineControl: not IsObject"
				   log_Mic_stuff(emsg)
				   throw emsg
			   }
			   DgnEngine.Register(0)
			   log_Mic_stuff("DgnEngine=Dragon.DgnEngineControl registered")
		   }
		   catch e {
			   emsg := "ERROR: caught: ComObjCreate DgnEngine=Dragon.DragonEngineControl:" "`n" . "`t" . exception_msg(e)
			   log_Mic_stuff(emsg)
			   throw emsg
			   return
		   }
		   try {
			   log_Mic_stuff("trying  to access speaker_name = DgnEngine.Speaker")

			   speaker_name := DgnEngine.Speaker
			   log_Mic_stuff("DgnEngine=Dragon.DgnEngineControl speaker_name=<" . speaker_name . ">")
			   ;; NO CLEANUP: DgnEngineControl <--  this is where I used to try to clean it up
		   }
		   catch e {
			   emsg := "ERROR: caught:  trying to access speaker_name = DgnEngine.Speaker" . "`n" . "`t" . exception_msg(e)
			   log_Mic_stuff(emsg)
			   throw emsg
		   }
		   if( speaker_name == "" )
		   {
			   emsg := "EXPECTED exception condition - not ERROR"
			   . "`n`t" . "speaker/user profile NOT found"
			   ;;. " `nDgnEngine=Dragon.DgnEngineControl should be already closed"
			   log_Mic_stuff(emsg)
			   throw emsg
			   ;; ^^ throwing, because while not an error
			   ;; don't want to have to check return values
			   ;; i.e. using throw/exception for unusual circumstancesg
			   ;; profile not running?
			   return
		   }
		   log_Mic_stuff("speaker/user profile FOUND: " . speaker_name)
		   ;; . "`n`tDgnEngine=Dragon.DgnEngineControl should be already closed")

		   try {
			   log_Mic_stuff("trying: DgnMicBtn := ComObjCreate(Dragon.MicBtn) start")
			   DgnMicBtn := ComObjCreate("Dragon.MicBtn")
			   DgnMicBtn.Register()
			   DgnMicBtn.AutoRegister := 1
			   DgnMicBtn.Enabled := 1
			   log_Mic_stuff("OK: DgnMicBtn := ComObjCreate(Dragon.MicBtn)")

			   ;;OnExit("Cleanup_ComObjects_DgnEngine_and_DgnMicBtn_and_ExitApp")
		   }
		   catch e
		   {
			   emsg := "ERROR: caught: opening Dragon.MicBtn`n" . "`t" . exception_msg(e)
			   log_Mic_stuff(emsg)
			   throw emsg
		   }
	   }
	   catch e {
		   emsg := "ERROR: caught Exception in open_DgnMicBtn_MicBtn`n" . "`t" . exception_msg(e)
		   log_Mic_stuff(emsg)
		   throw emsg
	   }
	   log_Mic_stuff("end: open_DgnMicBtn_MicBtn")
   }



==  conjectures about stalls and hangs and deadlocks ==

I am sure that many of the stalls and hangs and deadlocks arise
because of my stupidity.

Similarly,  stupid me suspect that many of the stalls and hangs and
deadlocks arise because of atomicity issues with respect to AutoHotKey
events - e.g. having a timer to turn the microphone off occur while
the existing code to turn the microphone off is running.
unfortunately, AutoHotKey has only limited mechanisms to handle such
atomicity issues, such as thread priority and a version of critical
sections that really isn't what a hardware guy would call a
multiprocessor critical section.

It might've been smart for me to write my own critical section code
for AutoHotKey.  But apart from the fact that that probably needs to
fall down to assembly - AFAICT AutoHotKey really only has a single
process model and is not properly multiprocessor aware (much like most
JavaScript engines) --- even if AutoHotKey had high-level access to
multiprocessor synchronization and atomicity mechanisms, I would have
been reluctant to use then because that just opens a Pandora's box of
more stalls and hangs and deadlocks.

And even after I had done some of the above, I am fairly certain that
there were nevertheless still residual stalls and hangs and deadlocks,
relating to the Dragon/Windows, objects.  Quite possibly due to me not
using direct resource allocation.

But in any case...  IMHO one of the best aspects of the UNIX
philosophy was to use lightweight processes that encapsulate many
resource allocation issues.  in many cases, although certainly not
all, killing a process will deallocate many of the resources that it
is holding.

Hence, putting problematic code in a separate process will often paper
over resource management issues - when the process dies, all of its
resources get cleaned up nicely (one might wish).

and indeed, separating my Dragon microphone off timer code into a
persistent timer process and a transient script to turn the
microphone off eliminated almost all of my stall/hang/deadlock
issues.

this is worked well enough that I consider it a BKM not just for
manipulating Dragon COM object's but in general.  e.g. it is
unfortunately often necessary to have a speech command spin waiting
for a new window to open, etc.  If the performance overhead of
spawning a transient process to do a task, which then immediately
exits is acceptable, it is my BKM to use this approach for speech
commands, since new invocations of an AutoHotKey script can be
configured to kill existing hung instances.


I have not yet refactored much code other than the timer microphone
off threshold to use this persistent/transient process, but I do so as
life goes on.

Worth noting is that nearly all of my AutoHotKey speech commands are
themselves in scripts invoked transiently from Dragon basic scripting
-- which I believe is one reason why I am much less annoyed by
stall/hang/deadlocks in my hybrid Dragon AutoHotKey speech command system.
