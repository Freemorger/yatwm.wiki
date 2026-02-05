The `general` table in yatwm is a config table with some basic info.   
Current covered ver: v0.1.1    
Fields:
## Mainmod 
`mainmod` field specifies main shortcut modifier. You may use mainmod as just `mod` in shortcuts.    
### Default value
"super" / "win" - Super key (aka "Win")   
### Permitted values
"Super" / "win" - Super key (aka "Win")    
"Alt" - alt key   
"Shift" - shift key    
"ctrl" / "control" - ctrl key
### Example
```toml
mainmod = "alt"
[shortcuts]
"mod+t" = {command = "alacritty"}
```
## Sh
`sh` field specifies which shell should yatwm use for running shortcuts in.
### Default value
"sh" - generic shell, available on most *nix systems. Though it's may be not what you usually use.
### Permitted values
Strings with your shell name. The important thing is, it should be working.     
On linux and some other systems you may check your current shell using `echo $SHELL` terminal command.    
### Example
```toml
sh = "bash"
```
## Focus_new
`focus_new` field is a boolean (true/false) value that determines whether WM should focus on new window or not.   
In other words, if new window was just opened and `focus_new` set to `true`, WM would focus it.   
### Default value
`true`
### Example
```toml
focus_new = false
```
## def_wrksp_ctr
`def_wrksp_ctr` means "Default Workspaces Count". It determines how much workspaces will be created on start.   
You'd likely need to set this value based on how much workspaces you need.    
Since `switch_workspace` shortcuts creating new workspace if there is no yet, this field is more of QoL.   
### Permitted values
Non-zero integers
### Example
```toml
def_wrksp_ctr = 5
```