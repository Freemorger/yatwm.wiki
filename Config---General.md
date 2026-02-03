The `general` table in yatwm is a config table with some basic info.   
Current covered ver: v0.0.4    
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
"mod+t" = "alacritty"
```
## Sh
`sh` field specifies which shell should yatwm use for running shortcuts in.
### Default value
"sh" - generic shell, available on most *nix systems. Though it's may be not what you usually use.
### Permitted values
Strings with your shell name. The importnat thing is, it should be working.     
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