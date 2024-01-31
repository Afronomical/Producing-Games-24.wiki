# Early Content
This is rushed documentation, and as such focuses purely on the most basic aspects of the patient behaviour, and seeks to set out proper methods of communicating about the patients more than anything

## Patient Stats
Patients may eventually have many stats tied to them, but right now each patient will have a unique name, and a personal health stat, both starting at and being capped at 20, with no current lower limit.

### Patient States
State Name | Behaviour | Triggers | Ending
---|---|---|---
Wandering | Moving almost randomly, and very slowly, avoiding objects or walls | The wandering event listed in Sim | The player interacting with the patient
Escorted | Moving back to their room, moving at the player walk speed, avoiding objects or walls | The player bringing the patient out of wandering state | Either getting back to there bed, or being left by the player
Abandonded | Standing still in place | The player leaving a specific radius around them while they were being escorted | The player reentering their radius, which sets them back to escorted, or the night ending, setting them back to wandering
In Bed | Lying in bed, doing nothing | The game beginning, or them reaching their bed while being escorted | The wandering event, dying
Dead | The patient is not interactible, but is still in the bed, limp | Heart attack | None

### Patient State System
For the purposes of this table being implemented, a suitable patient state system needs to be implemented. This system needs to be capable of holding any of the above states and more.