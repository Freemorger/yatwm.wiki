Covered version: v0.2.1

# Main info and basic shortcuts

In yatwm, shortcut is a bind that executes some shell command upon a keyboard execution.    
Shortcuts could only have 1 key (e.g. `t`) and up to 4 modifiers (super, alt, shift, control).     
Config file has `shortcuts` table.    

Shortcuts may run shell command through `command` option or some yatwm actions which is listed later.   

### Example command shortcut
Following is a command shortcut example in config.
```toml
[shortcuts]
# Use main modifier key with t.
"mod+t" = {command = "alacritty"}  
# Main modifier is specified in general table. See `https://github.com/Freemorger/yatwm/wiki/Config---General#mainmod`
"ctrl+alt+b" = {command = "firefox"}
```

# Wildcards
Since `0.2.1`, yatwm presents some wildcard patterns.
## `|NUMBER|`
`|NUMBER|` wildcards grabs all keys in range of 1..9.   
**Alternative name**: `|ANYNUM|`
### Example
```toml
"alt+|NUMBER|" = {..}
```
## `|WILDCARD|`
`|WILDCARD|` grabs all keyboard keys: letters, digits, etc.    
**Alt name**: `|ANYKEY|`
## `get_from_cut`
`get_from_cut` is a specific wildcard pattern for macro arguments that would receive key from shortcut. 
### Example
```toml
# Alt+1..alt+9 would work and pass the digit to macro
# See macro wiki for more info
# https://github.com/Freemorger/yatwm/wiki/Config-Macros
"alt+|NUMBER|" = {expand_macro = ["switch!", {get_from_cut = {}}]}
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
## `focus_other`
FocusOther lets you focus other window on your screen. 
### Permitted values
Integers.
### Example
```toml
 # Would focus window that are right to you currently focused
"mod+shift+l" = {focus_other = 1}
 # Would focus window that are left to you currently focused
"mod+shift+h" = {focus_other = -1}
```
## `expand_macro`
ExpandMacro executes specified macrocommand with specified args. For more info about macros, see [macros wiki page](https://github.com/Freemorger/yatwm/wiki/Config-Macros). You may expand pretty much any macro except `define`     
### Permitted values
First value is macro name (string), second - arguments that we're passing. 
> [!NOTE]
> It doesn't matter whether your `[macros]` table defined before or after `[shortcuts]`.   

> [!NOTE]
> You may use `get_from_cut` if macro is parametrized. for more info, see [this](https://github.com/Freemorger/yatwm/wiki/Config-Shortcuts#get_from_cut)
### Example
```toml
[macros]
"grabto2" = {
    define_actions = [
        {move_to_workspace = 2},
        {switch_workspace = 2}
    ]
}
[shortcuts]
"alt+shift+2" = {
 # passing no args
    expand_macro = ["grabto2", {none = {}}]
}
```