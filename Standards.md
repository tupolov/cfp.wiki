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

There should also be a folder called data for all image/sound related assets. I.e. b_usarmy\data

### Classnames

In general Classnames should start with faction classname I.e. CFP_B_USARMY_Soldier_01, CFP_B_USARMY_Car_01.

For regular armed forces we recommend the following set of units and vehicles:

#### Units

#### Vehicles

### Custom Assets and Textures
Faction custom models should be placed in the faction folder.
Faction custom textures and material files (RVMAT) should be placed in the faction\data folder.
Faction UI icon images should be placed in the faction\data\UI folder.
Faction unit preview images should be placed in the faction\data\UI folder.
Faction UI icon images should be name using the faction classname I.e. icon_cfp_b_usarmy_car,paa
Faction textures should be named using faction classname i.e. cfp_b_usarmy_car_exterior.paa
Faction preview images should be named using faction classname i.e. preview_cfp_b_usarmy_car.paa

### Event Handlers & CBA Compatibility
To ensure compatibility it's imperative that any new unit/vehicle define inherits event handlers from its base class. ORBATRON generated faction units have this configured by default. Custom created factions should ensure the following when creating a config for a new unit/vehicle:

`Class grandparentClass;`

`Class parentClass : grandparentClass {`

    `Class Eventhandlers;`

`};`

`class myNewClass : parentClass {`

    `your config in here`

    `Class EventHandlers: Eventhandlers {`

        `Class ADDON {`

            `Init = "blah";`

        `};`

    `};`

`};`

### Loadouts & Randomisation

## Common Assets