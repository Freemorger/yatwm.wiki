Covered version: v0.1.1

# Main info and basic shortcuts

In yatwm, shortcut is a bind that executes some shell command upon a keyboard execution.    
Shortcuts could only have 1 key (e.g. `t`) and up to 4 modifiers (super, alt, shift, control).     
Config file has `shortcuts` table.    

Shortcuts may run shell command through `command` option or some yatwm actions which is listed later.   

Following is a command shortcut example in config.   
### Example command shortcut
```toml
[shortcuts]
# Use main modifier key with t.
"mod+t" = {command = "alacritty"}  
# Main modifier is specified in general table. See `https://github.com/Freemorger/yatwm/wiki/Config---General#mainmod`
"ctrl+alt+b" = {command = "firefox"}
```
# Action shortcuts
To manipulate YATWM state, you may do other thing rather than `command = ..`.
## `switch_workspace`
SwitchWorkspace switches yatwm to other workspace, and creates new with that index if there is no one currently.   
### Permitted values
Positive Integers or 0. 
### Example usage
```toml
[shortcuts]
# Switches you to first workspace
"mod+alt+1" = {switch_workspace = 1}
"mod+alt+2" = {switch_workspace = 2}
# and so on...
```
## `delta_workspace`
DeltaWorkspace applies some delta to your current workspace index. Useful to go to next or previous workspace.   
### Permitted values
Positive or negative integers. 0 won't do anything.
### Example usage
```toml
[shortcuts]
# Switches you to next workspace if there one
"mod+alt+h" = {delta_workspace = 1}
# Switches you to previous workspace if there one
"mod+alt+l" = {delta_workspace = -1}
# Other values are less likely needed in practice,
# but go with them if you really need.
# ultimately, yatwm tries to be configurable.
```
## `move_to_workspace`
MoveToWorkspace moves your currently focused window into other workspace.   
### Permitted values 
Non-negative integers   
### Example usage
```toml
# Moves your current window to workspace 2
"mod+shift+2" = {move_to_workspace = 2}
```
## `complex`
`Complex` is a way to combine several actions into one. It's what you could roughly call "a script" but with yatwm actions.  
### Permitted values
Other actions
### Example
```toml
# move to 2nd workspace and switch to it
"alt+shift+2" = { complex = [
    {move_to_workspace = 2},
    {switch_workspace = 2}
]}
```
## `cfg_reload`
CfgReload allows you to dynamically reload yatwm configuration. So if you edit your config file and run shortcut with `cfg_reload`, yatwm would try to load new config you just wrote.   
### Permitted values
Due to technical reasons, `cfg_reload` currently needs any **non-zero integer** as value. The value wouldn't affect anything, but it has to be and has to be a non-zero integer.
### Example
```toml
"mod+alt+r" = {cfg_reload = 0}
```