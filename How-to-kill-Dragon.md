It is probably best to try to kill or restart Dragon nicely.

SpeechStart+ provides a "restart Dragon"  command that many find useful. Some of us however I found that even it hangs.

Many find the following batch file usefu:



` @echo off`
 `taskkill /IM dgnria_nmhost.exe /F /T`
 `taskkill /IM nsbrowse.exe /F /T`
 `taskkill /IM dragonbar.exe /F /T`
 `taskkill /IM dgnuiasvr.exe /F /T`
 `taskkill /IM dgnuiasvr_x64.exe /F /T`
 `taskkill /IM formfiller.exe /F /T`
 `taskkill /IM natspeak.exe /F /T`
 `taskkill /IM KBProcHandler.exe /F /T`
 `taskkill /IM KBPro.exe /F /T`
 `taskkill /IM pcbvWndProc1928.exe /F /T`
 `taskkill /IM ProcHandler.exe /F /T`

I had some FUD about possibly corrupting Dragon data structures by killing it arbitrary points in time.

Edgar: "For at least 10 years I used "Kill_Dragon.bat" or a C# equivalent many times every day (20+). In that entire time I only experienced 1 corrupted user profile (just recently). "