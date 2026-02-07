## Welcome to the yatwm wiki!   
YATWM stands for "Yet Another Tilling Window Manager". It's build on classic X11 window protocol, which is supported on linux, BSDs, and through xquartz - on macos.    
YATWM is simple, lightweight and highly configurable (even has config macros). You may write your configs in `~/.config/yatwm/yat.toml` file. Config specifications are described on `Config/..` pages in this wiki.     
## Getting started
### Prerequisites 
You would need those installed on your machine:  
1. Xorg server - install from your package manager  
2. Rustc, cargo - install using [rustup](https://rustup.rs) script
### Getting repo and building
Since YATWM isn't yet present in package managers, you may build it yourself.   
```sh
# Clone repo with minimal depth (to make it faster and lighter)
git clone --depth 1 https://github.com/Freemorger/yatwm.git  
# Go to yatwm dir
cd yatwm
# Build (you would need rustc and cargo installed, see `rustup`)
cargo build --release
```
### Running 
Before running yatwm, please install Xorg server on your system through your package manager.   
Then, you have several options.   
1. Run straightaway
```sh
# If you're in tui
./yatwm 
```
2. X11 way:
```
# Add those to you `.xinitrc`:
exec path/to/yatwm
# Then, run `startx`. You also may enable `startx` on your system startup. See your init system manuals...    
```
3. Desktop Manager way:
Many of us use DMs like `sddm`, `lightdm` and others. To add yatwm into those, please check their manuals.
## Usable Example config    
This is a pretty much usable basic config. For more info about each config field, please check out wiki `Config ..` pages for each table or start with a [config main wiki page](https://github.com/Freemorger/yatwm/wiki/Config:-main-info)
`~/.config/yatwm/yat.toml`:
```toml
[general]
# Mainmod is your main shortcuts modifier, which would be referred as `mod`
# Super is the other name of Win button
mainmod = "super" 
# Change it to your shell. You may check it on most systems using `echo $SHELL` terminal command
sh = "bash" 
# Default workspace count (just a bit of QoL)
def_wrksp_ctr = 3

[shortcuts]
# Use mod+alt+r to reload config on-fly
"mod+alt+r" = {cfg_reload = 0}
# Use Super+t to run terminal (alacritty or change to other). Ensure its installed
"mod+t" = {command = "alacritty"}
# Use Super+d to run rofi (app selector utility) or change to other. Again, ensure install
"mod+d" = {command = "rofi -show drun"}
# Use Super+b to run firefox (or change to other browser). 
"mod+b" = {command = "firefox"}

# Switching to workspaces (add more if needed)
"mod+alt+1" = {switch_workspace = 1}
"mod+alt+2" = {switch_workspace = 2}
"mod+alt+3" = {switch_workspace = 3}

# Going to next workspace (only if it already exist)
"mod+alt+h" = {delta_workspace = 1}
# Going to previous workspace (only if exists)
"mod+alt+l" = {delta_workspace = -1}

# moving to other workspaces
"mod+shift+1" = {move_to_workspace = 1}
"mod+shift+2" = {move_to_workspace = 2}
"mod+shift+3" = {move_to_workspace = 3}
```
## What's next?
- Rice your yatwm - see [Config main info wiki page](https://github.com/Freemorger/yatwm/wiki/Config:-main-info)    
- Enjoy it.