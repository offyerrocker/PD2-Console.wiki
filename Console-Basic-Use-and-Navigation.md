# BASIC USE

By default, the Console is not bound to a key. 
You will need to bind a key to toggle the Console window in order to use the Console. (See Console Keybinds documentation for more information._
The rest of the keys named on this page cannot be rebound.

The Console window has **no mouse** interactivity; **all actions in the Console are controlled by the keyboard**. 
Sorry, there are no plans to support a virtual keyboard controlled by controllers/gamepads/DDR dance-pads/steering wheels at the moment.

Generally speaking, the Console follows intuitive design rules for text input with regards to navigation, appearance, and use. If you've ever used any digital text editor in your life (or even a developer console in another video game), you're probably fine. 

At the very bottom is your "input line". This is where any input you type to the console will appear.
It will appear in white. 
Currently, there is no syntax highlighting.
Text input is currently configured for an American QWERTY keyboard. Special characters with accents (for example: é,ö,ÿ) cannot be input without pasting your clipboard. I will address this in the future.

Holding SHIFT will cause your next input to be a capital letter, or special punctuation, if applicable. (for example: a -> A; s -> S; 1 -> !; ' -> ") This should work with any SHIFT key, including LEFT SHIFT, RIGHT SHIFT, or plain old SHIFT.

LEFTARROW and RIGHTARROW can be used to move the "caret" character (aka cursor; appears as "|" separator character) left or right in the text input field. Your next input will appear at the caret's location.
Holding SHIFT whilst pressing or holding LEFTARROW/RIGHTARROW will select or deselect additional characters depending on your caret's original location and in which direction you are pressing the arrow key for. This should be intuitive. 
Additionally, pressing CTRL+A will select and highlight the entire contents of your input field.
If you have an active selection, your next _text_ input (This can be a letter, number, or punctuation/special character; or, pasting the contents of your clipboard) will remove the selection and replace it with your text input.

CTRL-V and INSERT can both be used to paste the text contents of your clipboard into the input field.
This will replace any selected text; else, the contents of your clipboard will be pasted at the caret's location, and the caret will be moved to the end of the clipboard's newly-pasted contents.
Currently, there is no support for copying text contents TO your clipboard. This function would be defined by the Application, so either it exists and I haven't found it yet, or it simply will not be added.

By default, Console output is **not** written and saved to a log file on your disk. You may change this at any time in settings (effective after heist/game restart, aka Lua reload point) or you may execute a command to manually save the current Console log data to the disk.

Console saves a temporary list of "command history" for your current session (here, session meaning "heist day".) 
You may navigate through this history with UPARROW and DOWNARROW for earlier and later command history. This history will wrap-around. 
Selecting history with UPARROW/DOWNARROW will replace your currently selected text. 

You may also use your last-entered command with the special command "//". (No spaces- must be exact match)
See "Commands" documentation for more information.

The vertical bar on the left are the "scroll bar" and "scroll handle". The position of the scroll handle will indicate where you are in the Console's history, much like any other window. 
The smaller the handle is, the more command history is present for your current session.
MOUSE WHEEL UP and MOUSE WHEEL DOWN will scroll up or down this history (by default, one line at a time; to adjust this speed, you may change Console's mod options.), and PGUP/PGDN will move up or down at a much faster rate (approximately one page of commands).

ENTER will submit your command to be processed and interpreted by the Console. The input field will be cleared as a result.
You may observe the results of the command in the console window, where they are output.

CTRL-ENTER, if currently browsing history with UPARROW/DOWNARROW, will re-submit the command that was already compiled when you ran it the first time. Using ENTER normally without holding CTRL will compile a new function (using loadstring() ), so if you are using past commands history, it is advised to use CTRL-ENTER to re-submit them if you have not made changes, for performance reasons.
If you are not browsing history when you use CTRL-ENTER, Console will kindly inform you of this fact.
