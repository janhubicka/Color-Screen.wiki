# New GUI usability issues
## Important (for roundtable)
 - On non-Mac undo is not accessible. It should be on Ctrl+Z but it tests for Meta+Z that probably is windows key but that has other meaning.
 - Preview can not be enlarged horizontally
 - Colored dots should be replaced by lines with arrows showing the basic coordinate vectors. (like in linear algebra textbooks)
   Similarly icons on the top probably could be a dot for center of coordinates and then horisontal/vectical arrow.
   It would be nice to add move button for draging the screen around
 - We miss interface for many new parameters and the screen detection
 - Save dialog should not offer detect variants for black and white scans (it will crash during rendering)
 
## Important but not needed for roundtable
 - Exceptions from save dialog are ignored
## Minor
 - Save dialog could be more similar to gimp or photoshop. First open file selector and once file is chosen open dialog with individual settings. The progress bar could close once saving is done
 - Hotkeys for the basic controls on the top should be visible somehow

# Other TODOS
## Honza
 - make colorscreen utility to display useful help
 - extend colorscreen utility by parameter to reduce out file resolution
 - prepare webpages
 - cleanup configure scripts
 - figure out how to produce binary package for Linux and Windows

## Linda
 - make GUI more practical for alignment
 - extend right panel by the new values
 - add support for screen detection
 - figure out how to produce binary package for MacOS

# Done (Honza)
 - be sure libcolorscreen builds on Windows
 - move TIFF file production from colorscreen utility to the main library; interface to Java

#Done (Linda)
 - Preview resizing
 - Main window resizing