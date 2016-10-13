# Dev
This page will provide help for setting up the dev environment.

Contents will be included
- Compile the plugin
- Implement new commands
- Package a UE4 binary for others to use
and more

# Compile the plugin
> Under construction

The plugin can be compiled in two ways.

1. Install it in a C++ UE4 project, plugin will be compiled when the UE4 project gets compiled
2. In Linux and Mac, the plugin can be compiled by itself using script `python client/scripts/build-plugin.py --engine_path ${UnrealEngine} --dev` which is demonstrated in the `Makefile`. The compiled binary will be produced in the folder `./client/script/tmp` relative to `UnrealCV.uplugin` and can be copied to a project or the UE4 engine. 
