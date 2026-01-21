Here are the design principles of NXDSKTOP.

## It uses applications for dialogs called "dapp" 

Protocol:
* if a dapp is cancelled - either X button or "Cancel" button the dapp returns "[]" on stdout (prints ""[])
* otherwise it returns data such as for example the file selected
* in the case of Yes/No dialog "yes", "no" or "[]" are returned. "[]" is in the case X is pressed.

## Executing tasks

As we are targetting slow systems we need to minimize the UI freeze by allowing other process be able to take control. This is achieved by using:

* non blocking main loop is used in for events from the Nano X server
* a task is separated in several steps or sub tasks:
    * launching a dialog
    * pooling for the result from the dialog, reading the result
    * processing the result and using the result for another process launch 

So the idea is that each sub task could be executed and different iteration of the main loop. This adds time breaks between the sub tasks, but prevents the user from perceiving UI freeze.
