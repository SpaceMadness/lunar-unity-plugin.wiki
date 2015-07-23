## Config Files
Config files store any number of custom commands (variables, bindings, aliases, etc). Every time you change the config variable, alias or binding - the changes are written to `default.cfg` file.  
  
Lunar also supports a 'startup' config `autoexec.cfg` which is loaded after `default.cfg`. If you want to execute a custom command when the game starts, it's better to put it into `autoexec.cfg` since `default.cfg` might be overwritten by the plugin.

# Creating Configs
Lunar automatically creates `default.cfg` when you change variable, alias or binding from the command line.  
You can manually create a new config with `writeconfig` command
```
> writeconfig myconfig.cfg
```
As a result, you will have a new config file with the contents of `default.cfg`

# Viewing and Editing Configs
You can view and edit existing configs with `cat` command:
```
> cat default.cfg
  // bindings
  bind [ prev
  bind ] next
  bind r restart
```
You can open existing config with system default text editor passing `-e` or `--edit` option:
```
> cat -e default.cfg
```

# Executing Configs
You can execute existing config file with `exec` command:
```
> exec default.cfg
```

# Tab Autocomplete
Single and double `Tab` autocomplete is fully supported with all config-specific commands.
