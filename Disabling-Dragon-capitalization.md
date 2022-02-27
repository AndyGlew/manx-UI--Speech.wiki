#FAQ

BRIEF:  in addition to explicit control of capitalization, Dragon dictation implicitly tries to track the beginning of sentences so that it can implicitly capitalize the 1st word in the sentence.  Unfortunately, this does not always work.

You can control yourself as in **https://www.nuance.com/products/help/dragon/dragon-for-mac/enx/Content/Formatting/Capitalization.htm**.

Eg you can say "nocaps word" or "no caps on ..."

Some AutoHotKey packages provide a "lowercase lock" feature: e.g. https://github.com/AndyGlew/manx-UI--Speech/blob/main/CapsLock%2B%2B_including_letter-killing-Thunderbird.ahk



DETAIL:

Dragon dictation is designed for dictating text in human readable documents.  You can control capitalization as described in **https://www.nuance.com/products/help/dragon/dragon-for-mac/enx/Content/Formatting/Capitalization.htm**

Dragon also provides  some **_implicit control of capitalization_**, e.g. trying to infer when you write the beginning of a sentence that should be capitalized.  Unfortunately this does not always work. It assumes that you are only dictating text, not intermixing dictation and typing.  It assumes that it can see all of the context, so that it knows when you are at the start of a sentence are not.  It can lose track,  e.g. when you have typed something yourself, or when you have moved to a different place in a document, particularly in a document or an application that is not fully speech-enabled, so Dragon cannot parse the context of your text entry point.

This applies to both the "Dictation" and the "Dictation & Commands"  recognition modes. The mixed dictation mode in particular makes it easy  for Dragon to lose track.

Moreover, many of us do not want Dragon to keep try to keep track at all.  E.g. for those of us who are using Dragon to compose program, not dictate documents.  or for those of us who are  making small fragmentary edits to existing documents, or who  have a less fluid dictation style.

As a result of these assumptions,  back and often appears to be arbitrarily or randomly capitalizing words. As you can see there are actually random, but  such capitalization is  frequently inconvenient.

How to avoid this inconvenient capitalization is a #FAQ.

---

You can say **"no caps on"**  and you will be in lowercase mode for a while, in just the same way that you can say "all caps on"  for a while.

However, as you  may have learned Dragon has an unfortunate habit of turning such "XXX on"  modes off  unexpectedly.

TBD: When do these modes get unexpectedly turned off?  command interaction?  Non-dictation?


---

Most of the experienced Dragon users on the KnowBrainer forum  advise  users to acquire the habit saying **"nocaps word"**  or **"lowercase word"** as needed.

Many also advise  users to get used to Dragon Commands such as **"lowercase selection"**

https://www.nuance.com/products/help/dragon/dragon-for-mac/enx/Content/Formatting/Capitalization.htm

---

I (Ag) have written an AutoHotKey package https://github.com/AndyGlew/manx-UI--Speech/blob/main/CapsLock%2B%2B_including_letter-killing-Thunderbird.ahk that provides a **"lowercase lock"**  feature, forcing all letters typed to lowercase. (The package also provides the ability to disable all letters  remedy other Dragon problems.)

---

See also:

[[Dragon implicit control of capitalization and spacing inside dictation]]

