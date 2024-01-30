# Hourly task table

For the purposes of right now, the reward for success is the reward listed in the rage mechanic table, i.e. +2 to sanity.

Task name | Location | Effect | Chance To Happen | Cost of Failure | Extra info
---|---|---|---|---|---
Pills | NPC's Bed | You have to give them medicine bottles | 70% | patient loses 2 health |
Injection | NPC's Bed | You have to give them an injection | 60% | -4 sanity |
Cardiogram | NPC's Bedside | You have to check the cardiogram | 80% | chance of cardiogram breakage increases 100% | Only triggers if NPC is in bed, can't happen at the same time as update board
Food | NPC's Bed | You have to get them food from the kitchen | 40% | Chance of patient wandering increases 200%, patient loses 1 health | feeding the patient successfully will bring the chance of that patient wandering down to its default value
Update Board | End of NPC's Bed | You have to update their board at the end of the bed, recording their state | 80% | -1 sanity, if the patient is the possesed patient, -10 sanity instead | Can't happen at the same time as cardiogram
Check comfort | NPC's Bed | Check the patient is comfy | 50% | -1 sanity, patient loses 1 health | Ideally this will include voice lines that change with sanity level

### Chance to Happen
Every shift, for each patient you have 2 tasks, from the table. These are the tasks you can find on the checklist. Each patients tasks will be different, i.e no patient could have pills twice, but more than one patient can have pills. The task chance shouldn't change while the game is running.

### Location
Any task that is set to the NPC's bed requires them to be there. If they have wandered off, you have to bring them back before you can complete the tasks. The negative effects of the task still trigger if the patient isn't there.

# Random Tasks
Random tasks are not registered on the checklist until you find a signifier of them, at which point the player will add it to the checklist themselves. These tasks can be requests from the patients, or responses to erratic behaviour from them.

Task name | Location | Effect | Chance to happen | Signifiers | Extra info
---|---|---|---|---|---
Wandering | Set list of possible locations | The patient is not in bed, but somewhere else, and you have to escort them back | 5% | Finding the patient, or seeing the empty bed |
Broken Cardiogram | NPC's Bed | The cardiogram needs to be fixed before it will work again. | 5% | In the patients room, there will be no beeping noise, but unless the player interacts with the cardiogram, it won't be registered as a task | If the cardiogram isn't working, there will be no alert given for heart attacks, or flatlines
Heart attacks | NPC's Bed | From the start of the event a timer will be set. After that amount of time, the patient will have a heart attack. If the player doesn't interact with them within 20 seconds, the patient will die. | 100 - patient health * 5 | If the cardiogram is working, it will alert the pager. Alternatively, the player going into the room. | This is the primary method of patients dying. This can also only happen if the patient is in there bed, and succeeding at the check will give the patient 1 health.

### Heart Attack chance to happen
The purpose of the heart attack chance to happen
