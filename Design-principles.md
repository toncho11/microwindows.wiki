Here are the design principles of NXDSKTOP:

## It uses applications for dialogs called "dapps" 
A dapp is a Nano X application that acts as a user dialog such as File/Folder select, Message Box, etc. They receive input via stdin (argv/argc) and output result via stdout (they print on the console).

Protocol:
* if a dapp is canceled (either X button or "Cancel" button) the dapp returns "[]" on stdout (prints "[]")
* otherwise it returns data such as for example the file selected
* in the case of Yes/No dialog "yes", "no" or "[]" are returned. "[]" is in the case X is pressed. In the case of "OK" then "ok" is returned.

## Dividing into subtasks

As we are targeting slow systems, we need to minimize the UI freeze by allowing other process be able to take control. This is achieved by using:

* non-locking main loop for events from the Nano X server
* a task is separated in several subtasks:
    * launching a dialog (dapp)
    * pooling for the result from the dialog, reading the result
    * processing the result and using the result for another process launch 

So the main idea is that each subtask could be executed in a different iteration of the main loop. This adds time breaks between the subtasks and helps prevent the user from perceiving an UI freeze.
