# Standards

## Factions
### Naming
State Actors - Faction class name should be in the following standard format:
* Addon - CFP
* Side - O | B | I | C
* Country Code (based on Alpha-2 country codes) - I.e. US
* Military Branch - I.e. Army, Navy, AirForce, Marines, Militia, Rebels
* Theatre - WDL for Jungle/Woodladn, DES for Arid/Desert, SNW for Artic/Winter
Examples - CFP_B_USARMY_DES, CFP_B_USCIA, CFP_B_UKARMY_DES, CFP_O_RUNAVY
 
Non-State Actors - Faction Naming
* Addon - CFP
* Side - O | B | I | C
* Group Name - I.e. ALQAEDA, ALSHABAAB, IS, IRA
Examples - CFP_O_IS, CFP_O_ALQAEDA, CFP_O_IRA

Faction Classnames should always be in UPPERCASE. When defining unit faction ensure that you also use uppercase I.e. faction = "CFP_B_USARMY"
 
### Folder Structure
All factions have their own folder under \x\cfp\addons\ this ensures that each faction has its own PBO. This allows groups to remove factions as needed.

Faction folders should be named that same as their faction classname but without CPF_ I.e. b_usarmy. All folder names must be lowercase to ensure compatibility with Linux.

Within the faction folder structure there should be the following files:
* $PBOPREFIX*
* script_component.hpp
* config.cpp
* CfgPatches.hpp
* CfgFactionClasses.hpp
* CfgVehicles.hpp
* CfgWeapons.hpp
* CfgGroups.hpp
Optional:
* CfgUniforms.hpp (if adding custom uniforms)
* CfgHeadgear.hpp (if adding custom headgear)
* CfgGlasses.hpp (if adding custom face wear)\
* CfgVests.hpp (if adding custom vests)

### Classnames
In general Classnames should start with faction classname I.e. CFP_B_USARMY_Soldier_01, CFP_B_USARMY_Car_01.

### Custom Assets and Textures
### Event Handlers & CBA Compatibility
### Loadouts & Randomisation

## Common Assets