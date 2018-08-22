This page will be explanation of all the init levels we use in MAS, which should act as a helpful timeline of startup events.

Init levels go from -999 -> 999. It is possible to use levels lower or higher than the limits, but renpy advises not to.
Python early is even before -999, and happens before `persistent` is loaded.

# early

## global (definitions)
The `Event`, `MASButtonDisplayable`, and `MASQuipList` classes are defined here.
Also basically the Event framework.

### imports
* singleton
* datetime

### constants
* MAS_MONIKA_Z - zorder for monika display
* MAS_BACKGROUND_Z - zorder for bg display
* EV_ACT* - EV action constants + list of those constants

### classes
* Event - core class that represents basically every topic
* MASButtonDisplayable - core displayable that can act as a button in custom displayables
* MASQuipList - quip manager class for easy quip management. Not used often, but can do random label launching nicely

## global (event-handler)
Flowcheck (FC) constants are defined here

### constants
* MAS_FC_* - flowcheck constants and list of them for DelayedAction framework

# -990

## mas_utils (definitions)
Core utility functions are defined here

### imports
* os
* shutil

### functions
* clean_gui_text - cleans gui text by removing key symbols
* tryparseint - attempts to parse a value into an int
* copyfile - copies files from one location to another 
* writelog - writes messages to mas log
* trydel - attempts to delete a file at a path

# -900

## global (zz_backup)
Runs the `persistent` backup system. All code here is not intended for runtime usage.

### imports
* os
* mas_utils

## mas_ics (zz_dockingstation)
Initializes image checksums and file maps for decoding images at runtime

### imports
* os

# -600

## global (event-handler)
Sets up the DelayedAction framework core.

### vars
* `persistent`._mas_delayed_action_list - static list of DelayedAction ids. initialized if None
* mas_delayed_action_map - runtime map of DelayedActions

### classes
* MASDelayedAction - class used for the DelayedAction framework

### functions
* mas_removeDelayedAction* - functions used for removing/dequeing DelayedActions
* mas_runDelayedAction - attempts to run DelayedActions
* mas_addDelayedAction* - functions used for adding/queueing DelayedActions

## mas_delact (event-handler)

### imports
* store

# -500

## global (event-handler)
Initializes the LOCK DB portion of the `Event` framework.

### vars
* mas_init_lockdb_template - lockdb template (designed to be modified when adding properties)
* `persistent`._mas_event_init_lockdb - actual database for lock data. Initialized if None
* `persistent`._mas_event_init_lockdb_template - stored lockdb template (used to check if properties have been added to the Event framework)
* `Event`.INIT_LOCKDB - sets this to the lock database

## mas_dockstat (zz_dockingstation)
initializes key dockstat constants

### constants
* blocksize - irl blocksize we should be using for any file I/O
* b64_blocksize - irl blocksize we should be using for file I/O with base64 encoded files

# -5 

## mas_sprites (sprite-chart)
Declares all the functions and constants used for DynamicDisplayable creation

### constants
**NOTE:** There are lots of constants here. Only including the ones that might need to be changed often.
* POSES - list of non-leaning poses
* L_POSES - list of leaning poses

### vars
* lean_clothes_blacklist - list of clothes that should disable leaning
* lean_hair_blacklist - list of hair that should disable leaning
* lean_acs_blacklist - list of accessories that should disable leaning

### functions
**NOTE:** there are lots of image generation functions here. Only including functions that might be used outside of here.
* init_acs - initializes an accessory for later use. **required for all accessories**

