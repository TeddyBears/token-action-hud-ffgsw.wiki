# Actions in TAH
This module add the following actions:
* Combat tab
  * List of weapons (For all Actors)
  * List of Combat skills (Not for vehicle)

<img src="https://github.com/user-attachments/assets/b5fa4085-13fc-443d-880c-9518c69f76fc" width="300">

* Skills tab
  * General, Knowledge and Social skills (For Character, Rival, Nemesis and Minion)
  * Crew role (For vehicle)

<img src="https://github.com/user-attachments/assets/7c3fa5ed-6102-4734-ae3e-917c1d0c6ad2" width="300">

<img src="https://github.com/user-attachments/assets/d688b23e-ad75-407e-bd0b-4eca3e95207d" width="300">

* Utility tab
  * Strain recovery (Not for vehicle)
  * Increase / Decrease Status effect for _boost_ <img src="https://github.com/user-attachments/assets/0441b577-6486-460f-b46b-09d9549aafdd" width="15"> dice (module settings)
  * Increase / Decrease Status effect for _setback_ <img src="https://github.com/user-attachments/assets/705c69fc-f39d-43c5-bb0e-c9e89191d29c" width="15"> dice (module settings)

<img src="https://github.com/user-attachments/assets/1f1feaec-63a4-42c8-9c21-16582e2f81e3" width="300">


# Action description
## Weapons
Do a skill test with the weapon

The item attachement modifiers and weapon status are used to set the dice pool

For vehicle weapon check if there is a crew member with the ability to use vehicle weapon. If more than one user can choose the crew member to do the skill test.

## Skills
Do a skill test

If the remove setback are displayed in the skill list of the actor sheet, they are used to the dice pool from TAH skill action.

Standard categories are : **Combat** (displays in the Weapons tab), **General**, **Knowledge** and **Social**. Imported skills that don't belongs to one of these categories are displayed in an **Other** category in the skill Tab of TAH

## Crew role
Check the skill associated to the crew role and do a skill test. 

If the crew role use the handling of the vehicle or is 'Pilot', the skill test is for piloting the vehicle. If the current speed of the vehicle is greater than 0, the difficulty is set with silhouette and current speed calculation (see rules books) 

If the crew rule use weapon of the vehicle, the skill check depends of the weapon. If more than one weapon is available for the vehicle the user can choose the weapon to use.

## Strain recevory
Based on [Post-Encounter Strain Recovery](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Helpful-macros#post-encounter-strain-recovery).

Check if the actor has balance Talent. If yes add force dices to the dice pool

## Status effects
In module settings you can activate options about status effects

To activate these options the module [Status Icon Counters](https://foundryvtt.com/packages/statuscounter) is required

You can use the module [Condition Lab & Triggler](https://foundryvtt.com/packages/condition-lab-triggler) to change the label and/or the image of status effects

### Allows to add status effects
In the utility tab of TAH, there are actions to increase / decrease the new status effect

<img src="https://github.com/user-attachments/assets/5460db9d-3c46-45c0-9009-cf33231914b8" width="300">

The status effects are also available in the menu **Apply status effects**

New status effects have (TAH) in their name

<img src="https://github.com/user-attachments/assets/7ebdf8cb-6f41-4208-940a-6775ac51e3a5" width="300">


### Apply status effects to the dices pool
By default, status effects are just reminders to add/remove boost or setback dice, for example. With this option, status effects apply modifiers to the dice pool when actions from TAH are used.

This works only for the status effects added by this module

<img src="https://github.com/user-attachments/assets/724b7a4d-fbc3-4560-9f61-399ce8eb74c1" width="300">

