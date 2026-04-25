# MCPServerV2 Wiki

Welcome to the `MCPServerV2` wiki for the `MCPServer` project.

`MCPServerV2` is a beginner-friendly Minecraft server launcher for Windows that helps people start Paper-based servers more easily and also includes a custom MCP plugin system built around `plugin.mcp` and `plugin.lua`.

This wiki is for two groups:
- Server owners who want to run and manage MCPServerV2
- Plugin makers who want to build custom MCP plugins

## What MCPServerV2 does

MCPServerV2 helps automate the early setup steps that many people normally do by hand:
- Detects Java and checks whether it is new enough for the selected Minecraft version
- Downloads and prepares a Paper server on first launch
- Accepts the Minecraft EULA automatically for the local setup flow
- Lets you choose Minecraft version and RAM
- Sets up a tunnel helper so you can share the server without a manual port-forwarding workflow
- Restarts the server automatically if it crashes
- Hosts custom MCP plugins through `MCPServerCore`

## How MCPServerV2 works

At a high level, the flow looks like this:
1. `start.bat` launches the setup flow
2. MCPServer prepares or downloads the correct Paper server
3. Paper loads the `MCPServerCore` plugin host
4. `MCPServerCore` scans the MCP plugin folder
5. Each MCP plugin folder is read through `plugin.mcp`
6. Matching Lua functions from `plugin.lua` are called for commands and events

## What makes MCP plugins different

Normal Paper plugins are jar files.

MCP plugins are folder-based plugins that use:
- `plugin.mcp` for plugin metadata and bindings
- `plugin.lua` for plugin behavior

That makes MCP plugins easier to start with for people who want a more readable scripting workflow.

## Recommended first version

If you are learning the MCP plugin system, start with `1.21.8` first.

That is the main reference version for the current plugin host flow.

## Wiki Pages

- [[Getting-Started]]
- [[Server-Usage]]
- [[Plugin-Development]]
- [[Plugin-Reference]]
- [[Releases]]

