## What is a PREFIX?
All tmux commands are issued with a PREFIX command, by default this is `CTRL+B`, but on the dev server this has been also aliased to `CTRL+A` (both will work). I will refer to this action as `PREFIX+` though out the document.  
As an example, `PREFIX+V` is `CTRL+A` (release) `Shift+V` (release), `PREFIX+c` is `CTRL+A` (release) `c`.

## Config File
I try to keep it uncluttered and well documented so that every possible line is easy to understand what is being preformed.

### Getting Started With TMux
Open a terminal, and enter `tmux new -s SESSION` this will create a new session with the name SESSION
You can also clone an existing session into a new session by entering `tmux new -s NEW_SESSION -t OTHER_SESSION` this will create a new session with the name "NEW_SESSION" but it will be cloned (windows and panes) from the existing session "OTHER_SESSION".

### Reattaching to an existing Session
Open a terminal, and enter `tmux ls`, this will show all running tmux sessions, if it says that it cannot connect to server, this means that you have no running tmux sessions. 
Enter `tmux attach -t SESSION` this will attach you to an existing session

## More Terminology
**Pane** is an a chunk of the current window/screen. You can have many panes in your current view of tmux and are also sometimes referred to as splits. Panes start with pane 1 in the top left, and auto change number based on placement.  
**Window** is a collection of panes, you can only view 1 window at a time, but you can have many windows listed at the bottom (starting with window 1), they auto renumber them selfs based on position, left being #1  
**Session** is a collection of windows, all of the individual windows and panes are inside of a single session. The session name is given down in the bottom left corner of the screen.   

## Most Commonly Used Commands
I try to keep all of the custom commands I add able to be entered with 1 hand

Here is a list of commands specific to Panes

| Pane Commands| Short Description | Example Use Case |
| :------------|:------------------| :----------------|
`PREFIX+v` | Create a new Vertical Split | _Want to Split the current window Vertically? This allows you to view 2 or more things at the same time._  
`PREFIX+V` | Create a new Horizontal Split | _Want to Split the current window Horizontally? This allows you to view 2 or more things at the same time._  
`PREFIX+SpaceBar` | Rearrange panes in current window | _Want to open 4 windows, have tmux organize them into 4 equal boxes? Hit `PREFIX+SpaceBar` 4 times! Or use any of the other layouts_  
`PREFIX+x` | Close Selected Pane | _Open too many panes? Want to close a few of them? Select and hit `PREFIX+x`_  
`PREFIX+z` | Toggle Zoom of Selected Pane | _This will "zoom" a pane to full screen, helpful if a single pane is very small (many of them open) or if you want to copy over 1 line out of a pane_  
`PREFIX+s` | Start "Synchronization" | _Open 2+ panes and want to type something into all of them? This is your command!_  
`PREFIX+S` | Stop "Synchronization" | _Are you typing into all panes and want it to stop? This is your command!_  

Here is a list of commands specific to Windows

| Window Commands| Short Description | Example Use Case |
| :--------------|:------------------| :----------------|
`PREFIX+c` | Create a new Window | _Want a unique window to split up/separate work visually?_  
`PREFIX+,` | Rename the current window | _By default, new windows are named after the shell, you can name them so you can more easily identify them._  
`PREFIX+X` | Closed Selected Window | _Too many open windows? Want to close a few of them? Select and hit `PREFIX+X` to close the full window!_ 
`PREFIX+`:arrow_up: | Move Window Left | _Need to rearrange your windows? This will move it to the Left 1 space_ 
`PREFIX+`:arrow_down: | Move Window Right | _Need to rearrange your windows? This will move it to the Right 1 space_  
`PREFIX+`:arrow_left: | Switch Window Left | _Need to switch your active window? This will switch active window to the Left 1 space_  
`PREFIX+`:arrow_right: | Switch Window Right | _Need to switch your active window? This will switch active window to the Right 1 space_   

Here is a list of commands specific to Sessions

| Session Commands| Short Description | Example Use Case |
| :---------------|:------------------| :----------------|
`PREFIX+d` | Detach from existing session | _Don't want to use tmux anymore? But still want to keep the session around? Then just detach and reattach later!_ 

Here is a list of builtin TMux Commands that are helpful but not the most intuitive in my opinion.

| Builtin Commands| Short Description | Example Use Case |
| :---------------|:------------------| :----------------|
`PREFIX+(` | Goto Previous Session | _Details Coming Soon :: TMux Builtin :: Subject To ReAssign_  
`PREFIX+)` | Goto Next Session | _Details Coming Soon :: TMux Builtin :: Subject To ReAssign_  
`PREFIX+L` | Goto Last Session | _Details Coming Soon :: TMux Builtin :: Subject To ReAssign_ 