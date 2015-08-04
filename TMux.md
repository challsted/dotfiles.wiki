## What is a PREFIX?
All tmux commands are issued with a PREFIX command, by default this is CTRL+B, but on the dev server this has been also aliased to CTRL+A (both will work). I will refer to this action as PREFIX+ though out the document. 
As an example, PREFIX+V is CTRL+A (release) Shift+V (release), PREFIX+c is CTRL+A (release) c.

## Config File
I try to keep it uncluttered and well documented so that every possible line is easy to understand what is being preformed.

## Starting to use TMux
After logging into the development server (ttsbx003) and switching user to tcadmin (dzdo -u tcadmin -i).
You simply execute the script in your home directory "tmux_login.sh"
This will create a tmux session with your userid as the session id (you'll see your userid in the bottom left of the screen)

## More Terminology
**Pane** is an a chunk of the current window/screen. You can have many panes in your current view of tmux and are also sometimes referred to as splits. Panes start with pane 1 in the top left, and auto change number based on placement.  
**Window** is a collection of panes, you can only view 1 window at a time, but you can have many windows listed at the bottom (starting with window 1), they auto renumber them selfs based on position, left being #1  
**Session** is a collection of windows, all of the individual windows and panes are inside of a single session. The session name is given down in the bottom left corner of the screen.   

## Most Commonly Used Commands
I try to keep all of my commands able to be entered with 1 hand

***

Command | Short Description | Example Use Case
--- | --- | ---
`PREFIX+c` | Create a new Window | _Want a unique window to split up/separate work visually?_  
`PREFIX+,` | Rename the current window | _By default, new windows are named after the shell, you can name them so you can more easily identify them._  
`PREFIX+v` | Create a new Vertical Split | _Want to Split the current window Vertically? This allows you to view 2 or more things at the same time._  
`PREFIX+V` | Create a new Horizontal Split | _Want to Split the current window Horizontally? This allows you to view 2 or more things at the same time._  
`PREFIX+SpaceBar` | Rearrange current windows panes | _Want to open 4 windows, have tmux organize them into 4 equal boxes? Hit `PREFIX+SpaceBar` 4 times! Or use any of the other layouts_  
`PREFIX+x` | Close Selected Pane | _Open too many panes? Want to close a few of them? Select and hit `PREFIX+x`_  
`PREFIX+X` | Closed Selected Window | _Too many open windows? Want to close a few of them? Select and hit `PREFIX+X` to close the full window!_  
`PREFIX+z` | Toggle Zoom of Selected Pane | _This will "zoom" a pane to full screen, helpful if a single pane is very small (many of them open) or if you want to copy over 1 line out of a pane_  
`PREFIX+s` | Start "Synchronization" | _Open 2+ panes and want to type something into all of them? This is your command!_  
`PREFIX+S` | Stop "Synchronization" | _Are you typing into all panes and want it to stop? This is your command!_  