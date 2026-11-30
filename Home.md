# NXDSKTOP help
Contains details on how to use the NXDSKTOP desktop environment and its subprojects such as nxjpeg.

## Starting
* You need to configure mouse support first. Please check [Nano X on ELKS](https://github.com/ghaerr/elks/wiki/Nano%E2%80%90X) instructions and [Troubleshooting](https://github.com/ghaerr/elks/wiki/Nano%E2%80%90X#troubleshooting). The two most common problems are incorrect serial mouse configuration and already existing `/tmp/nxsock`.
* Use `nxdsktop` or `nxdsktop -s` for slow systems. The "-s" option will disable the free memory display. This will reduce the number of UI redraws.
* You can also set `init=/bin/nxdsktop` in /bootopts to directly boot into NXDSKTOP. This also saves memory, but you won't be able to use "Exit to Terminal" menu item. Also you need to configure the mouse (MOUSE_TYPE and MOUSE_PORT) in /bootopts. But there might be some problems while using nxterm because of the start-up configuration that now is being bypassed.

### Alternative start

If you need to start heavy nano X app such as [luagfx](https://github.com/RetroBlit/luagfx) then you can use: `nano-x & nxdsktop & another_nanox_app`. This command has the effect that it avoids a memory peak cause by the current implementation of fork in ELKS.

## Quick keyboard shortcuts
* CTRL+A - force closes nxdsktop and Nano X, better use 'Exit to Terminal' menu entry.
* While viewing/editing a text file:
  * CTRL+X - closes an open file in text editor. The editor will propose to save the file.
  * CTRL+W - save file

## Editing a file 
By default the `edit` editor is used, but this can be changed to `vi` for example. In ELKS `edit` is a clone of [Mined](https://github.com/Stichting-MINIX-Research-Foundation/minix/tree/master/minix/usr.bin/mined) editor from Minix. The vi in ELKS is a version of Elvis editor which is a clone of vi. Here is a [complete list of commands](https://github.com/ghaerr/elks/wiki/Editors-in-ELKS#a-complete-list-of-commands-for-editmined) of edit/mined, currently the default editor in nxdsktop.

A new app called `nxedit` that uses the Nano-X API is almost ready. Nxedit will replace `edit` in the future.

## Viewing images
There are 3 color modes:
  * 4 color gray
  * 8 color gray (uses palette change)
  * 16 color EGA

There are 3 levels of smoothing. Level 1 is the default and level 0 disables smoothing. There are also 2 modes of rendering - per MCU and per band. nxjpeg has a log file `/tmp/nxjpeg.log`. All the documentation about nxjpeg is in the source file [nxjpeg.c](https://github.com/toncho11/microwindows/blob/start_menu/src/demos/nanox/nxjpeg.c). In the file, it is explained that an image needs certain adaptation in order to be used with nxjpeg under ELKS: 
```
convert input.png -resize 400x400\> -colorspace RGB -strip -sampling-factor 1x1 -define jpeg:dct-method=integer -quality 85 -interlace none -depth 8 -type truecolor -compress JPEG output.jpg
```
So the above command converts a .png image to .jpg, the image size is reduced to 400x400 and the rest of the parameters help with compatibility with the jpg format implemented in nxjpeg.

## Limitations
 * You can not use more than one file select or message box dialog in the same time
 * All applications and dialogs will be on top of the start menu (can not be improved)
 * Using `nxjpeg` in 8 gray colors mode will affect an already rendered jpg image in 16 colors
 * Currently 8 gray colors mode might be problematic on the PC-98 achitecture. It does not crash, but colors might not be the 8 gray colors that it is designed for
 * Image rendering can be (very) slow. It will be optimized in the future

