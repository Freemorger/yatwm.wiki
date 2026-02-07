Yatwm supports macros (macrocommands) in its config file, optional table `[macros]`. It's an advanced topic in yatwm configuration and may be not necessary for everyone, but nice for geeks because macros let you don't repeat yourself and do cool stuff.   
## `define` macro
`define` macro is basically just a string macro like C preproc. You may use defines in shortcuts using curly braces.   
### Example
```toml
[macros]
"keyA" = {define = "alt+a"}
[shortcuts]
"ctrl+{keyA}" = {command = "firefox"}
```
## `define_actions` 
DefineActions is a way to combine a bunch of shortcut actions into one macro. It may remind you [complex action](https://github.com/Freemorger/yatwm/wiki/Config-Shortcuts#complex) but with a name. Then call it in shortcut using `expand_macro`.      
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
    expand_macro = ["grabto2", {none = {}}] # put none here to pass no macro arguments
}
```
## `replace_all`
In my opinion, most interesting yet. It's like `define_actions` but also replaces all internal arguments to passed macro arg.
### Example (useful btw)
```toml
[macros]
"switch!" = {
    replace_all = [
        [
            {switch_workspace = 0} # this 0 would be changed to macro arg
        ], 
        {uint = 0} # determine argument type, 0 doesnt mean anything
]}
[shortcuts]
# mod+alt+1 would get you to 1st workspace
# ...
# mod+alt+9 would get you to 9th workspace
"mod+alt+|NUMBER|" = {expand_macro = ["switch!", {get_from_cut = {}}]}
```
