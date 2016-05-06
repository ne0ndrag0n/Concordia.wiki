This page chronicles miscellaneous, ongoing issues with development.

The major, ongoing issues will be listed under this page.

# Quick Coding Style Guide

This still needs to be written up, but here is a quick style guide as of 15 Jun 2015.

* 1TBS in C++
* Tabs for indentation and spaces for alignment
* PascalCase for object classes in both C++ and Lua. camelCase for object methods and variables in C++; Lua objects will use all-lowercase with underscore spacing to match Lua convention.
* Judicious use of dependencies; only add things that are deeply theoretical and done better by others (noise generation) or essential for quick-start (SFML).

# Branching

Almost all issues will require that a branch be created in order to work on the issue. Branches should follow the naming convention "issue/X", where X is the numeric ID of the issue in the Github issue tracker.