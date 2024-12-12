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

# Action description
## Weapons
Do a skill test with the weapon.

For vehicle weapon check if there is a crew member with the ability to use vehicle weapon. If more than one user can choose the crew member to do the skill test.

## Skills
Do a skill test

Standard categories are : Combat (displays in the Weapons tab), General, Knowledge and Social. Imported skills that don't belongs to one of these categories are displayed in an "Other" category in the skill Tab of TAH

## Crew role
Check the skill associated to the crew role and do a skill test. 

If the crew role use the handling of the vehicle or is 'Pilot', the skill test is for piloting the vehicle. If the current speed of the vehicle is greater than 0, the difficulty is set with silhouette and current speed calculation (see rules books) 

If the crew rule use weapon of the vehicle, the skill check depends of the weapon. If more than one weapon is available for the vehicle the user can choose the weapon to use.

## Strain recevory
Based on [Post-Encounter Strain Recovery](https://github.com/StarWarsFoundryVTT/StarWarsFFG/wiki/Helpful-macros#post-encounter-strain-recovery).

Check if the actor has balance Talent. If yes add force dices to the test
