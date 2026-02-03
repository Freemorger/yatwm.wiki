This page provides some some brief info about writing yatwm config generally.  
### Where?
Put your config in `~/.config/yatwm/yat.toml`. Create needed dir and file if you don't have one.   
> [!NOTE]
> If config was not found, the defaults for all fields will be set.   
### Format
Configs are written in [TOML](https://en.wikipedia.org/wiki/TOML) format. Currently, configs are being parsed as TOML v1.0.0 specification.   
### What is table and field?
Table is basically set with some config rules. Field is one of them. Every table has specific fields.   
Tables in yatwm config:
`[general]` - table with mixed general fields, like `mainmod` and others. [Wiki page](https://github.com/Freemorger/yatwm/wiki/Config---General)
`[shortcuts]` - table with user's custom shortcuts. [Wiki page](https://github.com/Freemorger/yatwm/wiki/Config-Shortcuts)         
### Case-sensitivity
Modifier strings (like `"super"`, `"alt"`, etc) are NOT case-sensitive. That basically means you may write modifier as "super", "SUPER" or "sUPeR", it would be interpreted the same. The same with keys. So `"mod+t"` would be interpreted the same as `"MoD+T"`  
But, other strings like shortcut values (command to execute) ARE case-sensitive. Be careful with that.     
### How do I learn about config fields?
This wiki provides up-to-date (or almost up-to-date) info about yatwm configs.   
See pages `Config ..`, like `Config General` and others.   