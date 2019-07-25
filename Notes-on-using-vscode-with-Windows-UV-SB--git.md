Notes on using vscode with Windows/UV/SB+/git

As far a source control - using git is simple and effective.
- Where possible, convert as many of your source files to type 19 (OS Folders) as possible. This will allow git to operate directly on folders that contain: Basic source, SB+ definitions (eg XXCONTROL, XXHELP, XXDEFN are all candidates for type 19).

- Dictionaries should **_not_** be converted to type 19 as I-type dictionaries contain compiled binary and won't play well with most source control systems. However, run a program to manage getting them in and out of a type 19 repository file before updating your source control system. Strip the binary code above attribute 9 from I-types and all should be good.

An example program I have:
* selects all dictionaries, compares each dictionary against a copy stored in the type 19 file, if it's changed it writes the the dictionary to the T19 file. Git manages the changes to this file. Same for voc entries.
You could also use a trigger to write a change anytime a dictionary is updated.