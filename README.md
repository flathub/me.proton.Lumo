## Shell extension

In order to get the shell extension working outside the app, you need to give Lumo host access. 

You also need to tell Lumo to execute commands like this. This command can be added in the memory for Lumo to remember in all future conversations. 
```
flatpak-spawn --host <COMMAND>
```
 ⚠️ This will enable Lumo to do everything on your system. Be careful !

## Local MCP Server

In order to get MCP Servers using the Local transport working, you need to give Lumo host access. 

You also need to set the Command as ```flatpak-spawn```, and the args as ```--host command```, with a single argument per line. 

Example with Frame0 running on the host : 

Command : ```flatpak-spawn```

Args : 
```
--host
npx 
-y 
frame0-mcp-server
```

Example with Frame0 running in the Frame distrobox : 

Command : ```flatpak-spawn```

Args : 
```
--host
distrobox
enter
Frame
--
npx
-y
frame0-mcp-server
```

## Host access

In order to get Lumo to run command outside the app's sandbox, you need to add the org.freedesktop.Flatpak permission. 

```
flatpak override --user me.proton.Lumo --talk-name=org.freedesktop.Flatpak  
```
⚠️ If you have the Shell connector enabled, Lumo will be able to do anything on your system. Be careful !

# For maintainers

## Source generation
To transform their package locks into flatpak sources, [flatpak-builder-tools](https://github.com/flatpak/flatpak-builder-tools) is used.

```sh
# Generate lumo-desktop sources for use with cargo
<path-to flatpak-builder-tools>/cargo/flatpak-cargo-generator.py -o cargo-sources.json <path-to lumo-desktop>/src-tauri/Cargo.lock

# Generate lumo-desktop sources for use with npm
flatpak-node-generator --no-requests-cache -r -o node-sources.json npm <path-to lumo-desktop>/package-lock.json
```
