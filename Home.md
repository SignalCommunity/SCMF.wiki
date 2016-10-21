# SCMF Wiki General Information

Here you mission makers will find pertinent information to get you started with working in SCMF.

# Loadouts

The way unit loadouts work has changed slightly from previous framework versions. Before you had 3 .hpp files: one for Blufor, Opfor and Indfor. Now inside the _Loadouts_ folder are several default unit loadouts. These can be freely edited, or you can create your own loadout by copying one and renaming it.
To select which loadout is going to be used in the mission, first open the CfgLoadouts.hpp. Lets assume that Blufor is the player faction. The following lines are what we are concerned with. 

    //BLUFOR FACTION (blu_f):
    #include "Loadouts\blu_us_m4_ucp.hpp"            // US: M4 - Gray/Green
    // #include "Loadouts\blu_us_m4_ocp.hpp"         // US: M4 - Tan
    // #include "Loadouts\blu_brit_l85_mtp.hpp"      // British: L86 - Multi-Terrain Pattern
    // #include "Loadouts\blu_ger_g36_fleck.hpp"     // German: G36 - Flecktarn Camo

By default the _blu_us_m4_ucp.hpp_ loadout is being used. If we wanted to use the British default loadout we would simply comment out the first loadout, and uncomment the British loadout like so:

    //BLUFOR FACTION (blu_f):
    //#include "Loadouts\blu_us_m4_ucp.hpp"            // US: M4 - Gray/Green
    // #include "Loadouts\blu_us_m4_ocp.hpp"         // US: M4 - Tan
    #include "Loadouts\blu_brit_l85_mtp.hpp"      // British: L86 - Multi-Terrain Pattern 
    // #include "Loadouts\blu_ger_g36_fleck.hpp"     // German: G36 - Flecktarn Camo

If you have created a custom loadout (lets call it Custom_Loadout.hpp), you would simply include the following line, and ensure that all the other loadouts are commented out.

    //BLUFOR FACTION (blu_f):
    #include "Loadouts\Custom_Loadout.hpp"   

# Briefings

The method for creating missions briefings has been changed for convenience. Now all you have to do is open your mission in the editor, click the POTATO tab at the top, and select the _Mission Briefings_ option. 
A window will pop up which will have text boxes for Situation, Mission and Administration, for each faction.
    
_Briefings tab_: http://i.imgur.com/mYHLMMX.png 

This is the information that should go under each heading.

**Situation**

Some background information on the mission. Keep it brief if at all possible. No mission critical information should be included here.

**Mission**

The objectives of the mission e.g _Secure Gorka then destroy the radar dish_.

**Administration**

Any information the logged in Admin need to be aware of, any logistical information, or any mission rules (e.g do not use enemy vehicles) go here.

