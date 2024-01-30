# Character Design
***
## Backstory (V.Rough, for ND to rework)
The character is a nun that has been hired by a religious agency (catholic Church) to look after some demon touched patients.

***
## Mechanics

Gameplay Mechanics 

Player Controls:

Move in a direction- WASD/ Left stick 

Look Around- Mouse/ Right Stick

Toggle between inventory slots- Mouse Wheel/Numpad/Top Bumpers

Crouch- Ctrl/ L3
- Makes you less visible, and move quieter, but much slower

Sprint- Shift/ R3
- Makes you move faster, but you make much more noise, and the sprint time is low. (Plus, this could upset patients that see or hear you, leading to more volatile behaviour?)

Jump- Space/ Y Button
- Not certain it is needed? Very low priority for now.


Inventory system
A toggle bar of several slots the player can toggle through to pick up and use. These objects can be interacted with by toggling over to the desired item before interacting with the left click/interact button
- The current size of the inventory is unknown, as it will depend on what the nurse sim and exorcism requires, so any implemented inventory needs to be flexible in size for now.

Interact With World: E key / A button

Flashlight- toggle on and off  F Key/ X button

Interacting with the world includes:
* Pick up objects
* Open Doors
* Peek through windows
* Interact with computers in the office
* Interact with nurse sim elements (cardiograms and the like)
* Hide in hiding place



## Sim Mechanics

Checklist of hourly tasks - these are stored on a clipboard the character must check to make sure they complete their tasks- these tasks will range from checking vitals, administering medicine and making sure the patients are in their beds.
- The checklist should be something you take from the office. You can choose not to take it, for more inventory space
- The Checklist will have the starting tasks on it, but finding more things that are wrong will add tasks too it.

Tablet with patient bios and basic vitals. There is a tablet with basic information about the player bios, like if they are in bed, if they're flatlining, and other basic info. During hunts the tablet stops showing any information.
- You can also choose not to take the tablet with you

Giving shots to patients to sedate patients who are upset or mad this is used to escort patients back to bed and take up inventory slots. 

Attaching/checking Cardio gram machines check the pulse of patients and are required to be reattached to patients to check off the patient being safe in bed.

# Prototype Requirements
### Medicine
The player has to be able to expend a medicine bottle from their inventory by interacting with a patient, and this has to be flagged by the quest system (which will eventually be put into the checklist). The interaction can only take place if the player has the medicine in their active inventory slot, and will immediatly empty their inventory slot. Their selected slot should stay the same, being the empty slot. There is currently no animation required, but later updates will likely add one. While the player is the one taking the action, and there is no current need for the NPC to respond, ideally there would be a flag launched by the NPC, even though it won't do anything, to prepare for changes that would need to be made later, when the NPC's would need to respond.

### Hiding
The player has to be able to hide in certain places. For the prototype, there should be a cupboard somewhere that can be hidden in, but ideally this would be easy to apply to any potential hiding place. There is no current need for animations, but the code needs to allow one being put in later.

# Stretch Goals
### Torch brightness levels
Pressing the G button will cycle through four brightness settings on the torch: Off, 1/3 light, 2/3 light and full light.

### Sprint Limit
Running for long periods of time will cause the player to be unable to keep running while it recharges. The player doesn't need to be able to see this bar. The specific length of time is up for balancing, so it needs to be easy to change. For now, the time to recharge fully from nothing should be 3 seconds, the amount of time you can run for should be 10 seconds, and if the player stops running before the time runs out, it should recharge at a rate of 1 second per second. If the player has less than 3 seconds left, they shouldn't be able to start running at all, and if they run out of stamina they shouldn't be able to start running until the stamina is full.

