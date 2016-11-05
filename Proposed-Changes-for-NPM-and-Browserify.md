## Overview
This page details the changes required to move OpenJSCAD.org to more modern versions of JavaScript, allow selection of modules (via require), and install via NPM.

## High Level Summary
1. Restructure Source into Modules
1. Restructure of HTML Viewer

## Restructure Source into Modules
1. Remove all global variables
1. Break dependencies between modules
  1. Add version to each module
  1. Import dependencies if required
1. Move functions to appropriate module if necessary
  1. Proposed modules
    1. SCAD functions (all)
    1. OpenJsCad CAD functions (TBD; those functions required by CLI?)
    1. OpenJsCad Viewer functions (viewer class)
1. Add 'namespace' to functions if necessary
1. Export functions for use in NODEJS, etc.

## Restructure of HTML Viewer
1. Create 'js' directory for storage of HTML page related scripts
1. Breakout scripts found in HTML page into small logical pieces
