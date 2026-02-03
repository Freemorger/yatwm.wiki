Covered version: v0.0.4 (partially; ctrl - since from upcoming 0.0.4)

In yatwm, shortcut is a bind that executes some shell command upon a keyboard execution.    
Shortcuts could only have 1 key (e.g. `t`) and up to 4 modifiers (super, alt, shift, control).     
Config file has `shortcuts` table. Following is a shortcut example in config.   
### Example shortcut
```toml
[shortcuts]
"mod+t" = "alacritty" # Use main modifier key with t. 
# Main modifier is specified in general table. See `https://github.com/Freemorger/yatwm/wiki/Config---General#mainmod`
"ctrl+alt+b" = "firefox"
```