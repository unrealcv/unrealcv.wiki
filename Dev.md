# Dev
> Under construction

This page will provide help about setting up the dev environment.

Contents will be included: How to compile the plugin, How to implement new commands, How to package a UE4 binary for others to use.

# Compile the plugin

The plugin can be compiled in two ways.

1. Install it in a C++ UE4 project, plugin will be compiled when the UE4 project gets compiled
2. In Linux and Mac, the plugin can be compiled by itself using script `python client/scripts/build-plugin.py --engine_path ${UnrealEngine} --dev` which is demonstrated in the `Makefile`. The compiled binary will be produced in the folder `tmp` and can be copied to a project or the UE4 engine. 
