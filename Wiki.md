# Actions in TAH
This module add the following actions:
* Combat tab
  * List of weapons (For all Actors)
  * List of Combat skills (Not for vehicle)
* Skills tab
  * General, Knowledge and Social skills (For Character, Rival, Nemesis and Minion)
  * Crew role (For vehicle)
* Utility tab
  * Strain recovery (Not for vehicle)
  * Increase / Decrease Status effect for _boost_ <img src="https://github.com/user-attachments/assets/0441b577-6486-460f-b46b-09d9549aafdd" width="15"> dice (module settings)
  * Increase / Decrease Status effect for _setback_ <img src="https://github.com/user-attachments/assets/705c69fc-f39d-43c5-bb0e-c9e89191d29c" width="15"> dice (module settings)

# Action description
## Weapons
Do a skill test with the weapon

The item attachement modifiers and weapon status are used to set the dices roll

For vehicle weapon check if there is a crew member with the ability to use vehicle weapon. If more than one user can choose the crew member to do the skill test.

## Skills
Do a skill test

If the remove setback are displayed in the skill list of the actor sheet, they are used in the dices roll from TAH skill action.

Standard categories are : **Combat** (displays in the Weapons tab), **General**, **Knowledge** and **Social**. Imported skills that don't belongs to one of these categories are displayed in an **Other** category in the skill Tab of TAH

## Crew role
Check the skill associated to the crew role and do a skill test. 

If the crew role use the handling of the vehicle or is 'Pilot', the skill test is for piloting the vehicle. If the current speed of the vehicle is greater than 0, the difficulty is set with silhouette and current speed calculation (see rules books) 

If the crew rule use weapon of the vehicle, the skill check depends of the weapon. If more than one weapon is available for the vehicle the user can choose the weapon to use.

## Strain recevory
Based on [Post-Encounter Strain Recovery](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Helpful-macros#post-encounter-strain-recovery).

Check if the actor has balance Talent. If yes add force dices to the dices roll

## Status effects
In module settings you can activate options about status effects
To activate these options the module [Status Icon Counters](https://foundryvtt.com/packages/statuscounter) is required

### Adds status effects for dices
Add status effects in the **Apply Status effect** menu. The name of status effects contains (TAH) to find them easily.

If the module [Condition Lab & Triggler](https://foundryvtt.com/packages/condition-lab-triggler) is used, the new status effect are added in this module settings

<img src="https://github.com/user-attachments/assets/7ebdf8cb-6f41-4208-940a-6775ac51e3a5" width="300">

### Allows to add status effects from TAH
In the utility tab of TAH, you can increase / decrease the new status effect

This option is compatible with the previous one. So you can increase / decrease the same status effect from the TAH or the **Apply status effects** menu

<img src="https://github.com/user-attachments/assets/5460db9d-3c46-45c0-9009-cf33231914b8" width="300">

### Apply status effects for dices roll
By default status effect are just reminder to add / remove boost or setback dices for example. With this options the status effects apply modifiers to dices rolls.

This works only for the status effects added by this module and path to the icons of them should not be modified. The path is the identifier.

<img src="https://github.com/user-attachments/assets/724b7a4d-fbc3-4560-9f61-399ce8eb74c1" width="300">

