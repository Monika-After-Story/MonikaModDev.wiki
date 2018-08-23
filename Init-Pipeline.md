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

# -999

## global (definitions)
sets not_finite_loop checking to 120 seconds instead of 60.
Also creates the log folder if it doesn't exist.

### imports
* os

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
* logrotate - does a log rotation for a given log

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

# -100

## mas_utils (definitions)
Initializes utility functions, mainly ones not needed super early

### imports
* datetime
* ctypes
* random
* cStringIO.StringIO

### functions
* tryparsefloat - attempts parsing a value into a float
* add_years - date adjusting function
* add_months - date adjusting function
* sod - takes a datetime object and returns it with time set to the "start of day"
* mdnt - takes a datetime object and returns it with time set to midnight
* am3 - takes a datetime object and returns it with time set to 3am
* randomblob - generates a random blob of data in a StringIO buffer

## global (splash)
checks if the DDLC archives are in the game folder.

# -45

## global (zz_dockingstation)
Initializes the DockingStation framework.

### imports
* os

### vars
* mas_docking_station - instance of `MASDockingStation`, centered around the characters folder

### classes
* MASDockingStation - class designed for easy base64 file i/o + checksums. (think giving files and taking monika out)

# -11

## mas_island_event (script-islands-event)
Sets up the island event image decoder function

### imports
* os
* store
* mas_dockstat
* mas_ics
* mas_utils

### vars
* islands_station - MASDockingStation instance centered around the islands folder

### functions
* decodeImages - decodes island images
* removeImages - removes island images

# -10

## global (script-affection)
Declares affection loading/saving functions.

## global (script-islands-event)
Decodes images.

### vars
* mas_cannot_decode_images - True if we failed to decode the images, False otherwise

## global (updates)
sets up some flags used by the updater. these things are mostly legacy for updating from super old versions.

### vars
* found_monik_ani - True means `persistent`.monika_anniversary is set. super old
* no_topics_list - True means we dont have the old random topics list. not really important anymore.

## mas_calendar (zz_calendar)
calendar constants

### constants
* CAL_TYPE_* - calendar Event types

## mas_hotkeys (zz_hotkeys)
state vars for enabling certain functions

### vars
* allow_dismiss - True enables dismissing, False disables

### functions
* allowdismiss - returns state of allow_dismiss

## global (zz_transforms)
only one thing. the image existence checker

### functions
* getCharacterImage - retrieves the Displayable of a character + expression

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

# -4

## global (zz_poemgame)
initializes some poemgame classes and functions

### classes
* MASPoemWord - version of PoemWord that includes Monika
* MASPoemWordList - encapsulates MASPoemWords into a list

### functions
* glitchWord - glitches the given text with odds for space / unicode. better to use giltchtext for fully glitched text.

# -3

## mas_piano_keys (zz_pianokeys)
initializes lots of backing framework for the piano game + menus

### imports
* pygame
* os

### constants
**NOTE:** contains a huge amount of constants. None are really useful outside of piano. Only going to mention somewhat important ones here.
* NOTE_SIZE - controls how many notes are played before we try matching when not in SONG_MODE

### vars
* log - log purely for piano keys. Dont use unless its piano related.
* pnml_db - PianoNoteMatchList main database. Used to show what songs can be played
* pnml_bk_db - PianoNoteMatchList backup database. Used for song matching in freestyle.

### classes
* PianoNoteMatch - represents a note phrase + lyrics in piano
* PianoNoteMatchList - represents a list of PianoNoteMatches (aka a song) in piano

### functions
**NOTE:** contains a huge amount of functions needed for JSON converting. None are useful outside of piano.

# -2

## mas_topics (script-topics)
Initializes topic-related constants and helper functions

### constants
* S_MOST_SEEN - percentage of seen topics. used in calculations for dividing topics into the seen groups. think of this as a percentage of the collection.
* S_TOP_SEEN - percentage of seen topics considered to be the most often seen. used in calculations for dividing topics into seen groups. think of this as an upper percentile.
* S_TOP_LIMIT - if the percentage of topics that fall under S_TOP_SEEN percentile is greater than this amount, then we use the S_MOST_SEEN percentage in dividing topics into seen groups.
* UNSEEN - chance out of 100 that we select an unseen topic
* SEEN - chance out of 100 that we select an already seen topic
* MOST_SEEN - chance out of 100 that we select a topic that has is considered over-seen

## global (sprite-chart)
Initializes MASMonika character object for hair/clothing/acs framework

### imports
* math
* namedtuple (UNUSED)

### classes
* MASMonika - represents Monika's clothes and hair and accessories
* MASPoseMap - helper class for mapping poses to images. Very specialized for MASAccessory
* MASAccessory - class representation of an accessory

### functions
* mas_drawmonika - drawing function used for DynamicDisplayables

## mas_poemgame_fun (zz_poemgame)
Poemgame-related functions initalized here
Everything here is suitable only for the poemgame, so not going to mention them here.

# -1

## _mas_root (definitions)
contains very powerful functions. not for the faint of heart

### functions
* glitchtext - copy of the existing glitchtext function. This was before I knew about `store`
* mangleFile - mangles a file by messing with its bytes
* resetPlayerData - resets `persistent` data. pretty dangerous

## global (definitions)
basically 4 billion startup-related stuff. Mostly small things that dont go anywhere else.
Also is where some base keymap stuff is set (not custom keymaps).

### imports
* datetime

### functions
* get_procs - retreives list of running processes if on windows
* is_running - checks if a process in the given list of process names is currently running
* is_file_present - checks if a file is present. **NOTE:** this uses relative directories and is bad choice for cross platform. Better to use os.access instead.
* mas_cvToHM - converts minutes into hour / minutes
* mas_cvToDHM - converts miniutes into a displayable form of hour / minutes
* get_pos - gets position of currently playing music
* delete_all_saves - deletes all saved games. (basically useless)
* delete_character - deletes a character file. (basically useless)
* pause - seems to be a variant of pause? unsure of usage
* enumerate_steam - returns installed Steam IDs from a steam install. Untested, unused, probably buggy

## evhand (event-handler)
Event menu constants and key functions. also contains some `Event` databases

### imports
* store
* namedtuple
* datetime

### constants
* LAST_SEEN_DELTA - time delta used for determining if a topic has been seen recently
* RESTART_BLKLST - list of topics that should **NOT** be pushed to the event stack on a restart if they were interrupted.

### vars
* event_database - `Event` database of main topics (random + pool)
* farewell_database - `Event` database of farewells
* greeting_database - `Event` database of greetings

### functions
* addIfNew - adds items to a list of they are not in there already
* tuplizeEventLabelList - takes a list of keys and an `Event` database and returns a (prompt, label) list suitable for menu displaying
* internalized versions of isFuture/isPresent/isPast (Event date comparison functions)
* internalized versions of hideEvent*/lockEvent*/unlockEvent* (Easy Event hiding / locking / unlocking functions)

## global (event-rules)
Initialzes static classes used for creating rule tuples for `Event`s

### imports
* datetime
* mas_utils

### constants
* EV_RULE* - rule type identifiers for the rule dicts in Event objects
* EV_NUM* - numerical repeat rule constants + list of them

### classes
* MASNumericalRepeatRule - creates / modifies / checks numerical repeat rules. aka repeat every x days/weeks/months/year
* MASSelectiveRepeatRule - creates / modifies / checks selective repeat rules. aka repeat when today matches this date/time criteria
* MASGreetingRule - creates / modifies / checks greeting rules. These are for deciding random chance of a greeting and/or should skip visuals
* MASFarewellRule - creates / modifies / checks farewell rules. These are for deciding random chance of a farewell
* MASAffectionRule - creates / modifies/ checks affection rules. These are used to determine if greetings/farewells should be shown **NOT UNLOCKED**

## mas_pong (pong)
Contains some label constants for pong. Nothing here would be useful outside of pong. These are mainly to help with label replacing API, but this is a bad idea for efficiency, so probably dont follow this paradigm. There is a renpy-native way of label mapping/replacing, so we should use that for api purposes.

## global (screens)
layour vars for the confirm quit popup

### vars
* layout.QUIT_YES - message shown when user hits yes to the confirm quit popup
* layout.QUIT_NO - message shown when user hits no to the confirm quit popup

## mas_affection (script-affection)
constants and core functions for the Affection system, as well as setting up the audit log

### imports
* os
* datetime
* mas_utils
* store

### constants
**NOTE:** too many constants here. Most are state-related and/or contain the thresholds for different states. Only listing the important order lists / maps here.
* _aff_order - affection states in the "natural order" of affection, from lowest to highest
* _aff_cascade_map - affection states in a map that routes an affection state to the next state closest to NORMAL
* _affg_order - affection group states in the "natural order" of affection, from lowest to highest
* _affg_cascade_map - affection group states in a map that routes an affection group to the next group state cloest to G_NORMAL

### functions
* audit - function for affection change auditing

## mas_anni (script-anniversary)
Declares helper anniversary build functions
**NOTE:** contains a pointer copy to `persistent`

### imports
* evhand
* mas_calendar
* mas_utils
* datetime

### functions
* build_anni - builds an anniversary date using the first_session datetime and the given advancers
* build_anni_end - same as build_anni, except gets the ending datetime of an anniversary

## mas_globals (script-ch30)
Meant to initalize globals. not really used though.

### vars
* dlg_workflow - True if we are in the middle of dialogue, False otherwise

## mas_compliments (script-compliments)
initializes compliment menu constants, the compliment database, and compliment quips

### vars
* compliment_database - `Event` database of compliments
* thanking_quips - single line quips used to thank player for compliments

## mas_farewells (script-farewells)
Sets up the farewell selection function

### functions
* selectFarewell - selects the farewell to use. This does a bunch of algorithm stuff.

## mas_greetings (script-greetings)
Sets up greeting types and the greeting selection function

### constants
* TYPE_* - greeting type constants

### functions
* selectGreeting - selects a greeting to use. This does a bunch of algorithm stuff

## global (script-introduction)
Not sure why this is here.

### imports
* mas_affection

## mas_moods (script-moods)
mood constants / database / functions

### constants
* TYPE_* - mood types

### vars
* mood_db - `Event` database for moods

### functions
* getMoodType - gets the mood type for a given mood label

## mas_ptod (script-python)
Creates the console for python teaching

### imports
* mas_utils

### constants
**NOTE:** all constants in here are purely for the console. No usage outside of this store.

### functions
* clr_cn - short variation of clear console function
* ex_cn - short variation of exit console function
* rst_cn - short variation of restart console function
* w_cmd - short variation of write command function
* x_cmd - short variation of execute command function
* wx_cmd - does both writing and executing of a command
* write_command - writes a command to the console. **Does NOT execute**
* clear_console - clears the console history and the current line
* restart_console - clears console history, current line, also displays the version text
* exit_console - disables the console
* exec_command - executes the currently written command. like pressing Enter
* get_last_line - gets last line from console history

## mas_stories (script-stories)
story constants and database

### vars
* story_database - `Event` database of stories

## global (script-topics)
functions core to the topic selection algorithm. Also seeds random.

### imports
* random
* songs
* evhand

### functions
* remove_seen_labels - removes labels that have already been seen from the given list
* mas_randomSelectAndRemove - randomly selects an element from the given list and removes it from the list
* mas_randomSelectAndPush - like mas_randomSelectAndRemove, but also pushes the event to the stack
* mas_insertSort - insertion sort an item into a list
* mas_splitSeenEvents - splits a list of seen events into seen and most_seen
* mas_splitRandomEvents - splits dict of events into seen and unseen
* mas_buildEventLists - builds the unseen / seen / most seen event lists
* mas_buildSeenEventLists - builds the seen / most seen event lists

## global (sprite-chart)
initializes MASAccessory objects

## global (updater)
Creates the custom displayable updater screen

### classes
* MASUpdaterDisplayable - custom displayable that does better update checking than the stock update check screen

## global (updates_topics)
one function

### functions
* clearUpdateStructs - deletes update data to save space

## global (zz_calendar)
Initializes calendar displayable

### imports
* json

### classes
* MASCalendar - displayable that allows for a selectable calendar or a viewing calendar

## mas_calendar (zz_calendar)
Calendar database and functions for it

### imports
* datetime
* json
* renpy

### vars
* calendar_database - complicated dict of dicts for storing calendar events. See the code for more info.

### functions
* genFriendlyDispDate - creates display friendly date/time from a datetime (its a bit more complicated than that though)
* save/loadCalendarDatabase - saving and loading
* addEvent* - functions for adding Events to the calendar
* addRepeatable* - functions for adding Repeatables to the calendar
* removeEvent* - functions for removing Events from the calendar
* removeRepeatable* - functions for removing Repeatables from the calendar

## global (zz_graphicsmenu)
creates the custom graphics menu displayable

### classes
MASGraphicsMenu - custom displayable for changing the render

## mas_hangman (zz_hangman)
initializes some hangman constants

### constants
* MONI_WORDS - list of monika's words

### vars
* hm_words - list of remaining hangman words
* all_hm_words - list of all hangman words

## hkb_button (zz_hotkey_buttons)
state vars for button enabling

### vars
* talk_enabled - True enables talk button, False disables
* music_enabled - True enables music button, False disables
* play_enabled - True enables play button, False disables
* movie_buttons_enabled - True enables play button, False disables (unused)

## mas_hotkeys (zz_hotkeys)
state vars for hotkey enabling

### vars
* talk_enabled - True enables talk hotkey, False disables
* music_enabled - True enables music hotkey, False disables
* play_enabled - True enables play hotkey, False disables
* mu_stop_enabled - True enables music volume lowering / stopping hotkeys, False disables
* no_window_hiding - True disables window hiding, False enables

## songs (zz_music_selector)
sets up music functions and the music menu

### imports
* os
* mutagen.mp3
* mutagen.oggopus
* mutagen.oggvorbis

### constants
**NOTE:** all song names and filepaths are constants here (official songs, not custom songs)
* PAGE_LIMIT - number of songs per page

### vars
* current_track - currently playing song
* selected_track - last selected track
* menu_open - True if the music menu is open, False otherwise
* music_choices - contains the music list
* music_pages - paginated music list

### functions
* adjustVolume - adjusts volume of an audio channel
* getVolume - gets volume of an audio channel
* getPlayingMusicName - gets the name of the currently playing song
* initMusicChoices - initializes the music menu
* isInMusicList - checks if a song is int he music menu list