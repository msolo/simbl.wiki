SIMBL is the SIMple Bundle Loader.

It enables various plugins like PithHelmet to run in Cocoa applications such as Safari.

# Current Release

https://github.com/msolo/simbl/releases/tag/SIMBL-0.9.9

# Installing SIMBL Plugins

Most plugins should come with an installer, however it's easy to do it yourself.

Plugins can be copied into `/Library/Application Support/SIMBL/Plugins` for all users, or `~/Library/Application Support/SIMBL/Plugins` for just your account.

SIMBL plugins are nothing more than standard Cocoa bundles created by XCode, with the addition of one key in the Info.plist. For further information, you can read [the SIMBL section](An-Armchair-Guide-To-Cocoa-Reverse-Engineering#why-use-simbl) in my [brief tutorial on Cocoa hacking](An-Armchair-Guide-To-Cocoa-Reverse-Engineering).

SIMBL was originally created when I was working on PithHelmet, but here are now a bunch of SIMBL plugins available. If you don't see yours listed, feel free to edit the list on the wiki.

# Bugs
If you think you've hit a bug, check the FAQ. If you're question hasn't been answered there, peruse the Issues List.

# History
You can follow NewDevelopments for semi-interesting information about SIMBL. There are some enhancements scheduled for the near future. The brave can try and make sense of the change log.

# Plugins
There are a number of SIMBL plugins to enhance a number of applications.

# Development
For more information about developing plugins that use SIMBL, you can try following the [SIMBL tutorial](SIMBL-Tutorial). You could also skip to the troubleshooting section.

If you are interested in modifying a particular Cocoa application, read the [Armchair Guide to Cocoa Reverse Engineering](An-Armchair-Guide-To-Cocoa-Reverse-Engineering).