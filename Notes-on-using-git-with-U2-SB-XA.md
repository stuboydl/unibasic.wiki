Notes on using git with U2/SB/XA

As far a source control - using git is simple and effective.
- Where possible, convert as many of your source files to type 19 (OS Folders) as possible. This will allow git to operate directly on folders that contain: Basic source, SB+ definitions (eg XXCONTROL, XXHELP, XXDEFN are all candidates for type 19), PAragraphs and any other text _things_ that should be under source control.

- Dictionaries should **_not_** be converted to type 19. They should be left as normal hash files as I-type dictionaries contain compiled binary and won't play well in a Type19. However, you can run a program to manage getting dictionaries (as source) in and out of a type 19 repository file before updating your source control system. Strip the binary code above attribute 9 from I-types and all should be good. I usually do this once a day to capture any changes.

An example program GET.DICTS:
* selects all dictionaries, compares each dictionary against a copy stored in the type 19 file, if it's changed it writes the the dictionary to the T19 file. Git manages the changes to this file. Same for VOC entries. You could also use a trigger to write a change anytime a dictionary or VOC is updated.