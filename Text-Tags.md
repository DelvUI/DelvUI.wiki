All labels can have text tags to format specific data of a unit.

#  Name Tags

## Generic
Note: The examples are assuming the unit's name is "John Doe".

| Tag | Description | Example |
| ----| ----------- | ------- |
| `[name]` | Full name | John Doe |
| `[name:first]` | First name | John |
| `[name:last]` | Last name | Doe |
| `[name:initials]` | Initials | J. D. |

## Player only
They behave exactly like the generic tags, but will only display if the unit is a player.<br>
Note: The examples are assuming the player's name is "John Doe".

| Tag | Description | Example |
| ----| ----------- | ------- |
| `[player_name]` | Full name | John Doe |
| `[player_name:first]` | First name | John |
| `[player_name:last]` | Last name | Doe |
| `[player_name:initials]` | Initials | J. D. |

## NPC only
They behave exactly like the generic tags, but will only display if the unit is a NPC.<br>
Note: The examples are assuming the npc's name is "Striking Dummy".

| Tag | Description | Example |
| ----| ----------- | ------- |
| `[npc_name]` | Full name | Striking Dummy |
| `[npc_name:first]` | First name | Striking |
| `[npc_name:last]` | Last name | Dummy |
| `[npc_name:initials]` | Initials | S. D. |

## Length cap for names
By adding `.#` (# being a number) at the end of a name tag, you can limit it's length.<br>
This works for all types of name tags.<br>
<br>
Examples assuming the unit's name is "John Doe":<br>
`[name.2]` = "Jo"<br>
`[name:first.1] [name:last.1]` = "J D"<br>
`[name:first.1]. [name:last]` = "J. Doe"<br>
`[name:first] [name:last.1]` = "John D"<br>
`[name:initials.3] [name:last]` = "J. Doe"<br>


# Health Tags
Note: The examples are assuming the unit's max health is 100000, and it's current health is 50000.<br>

| Tag | Description | Example |
| ----| ----------- | ------- |
| `[health:current]` | Current HP | 50000 |
| `[health:current-short]` | Current HP in kilo format | 50.0K |
| `[health:max]` | Max HP | 100000 |
| `[health:max-short]` | Max HP in kilo format | 100.0K |
| `[health:percent]` | Current HP % | 50% |
| `[health:percent-decimal]` | Current HP % including 1 decimal (100% displays as 100% still) | 50.0% |
| `[health:deficit]` | Total HP missing (nothing is HP were full) | -50000 |
| `[health:deficit-short]` | Total HP missing in kilo format (nothing is HP were full) | -50.0K |
| `[health:current-percent]` | Current HP % if the unit is not at 100%, otherwise Current HP | 50% (100000 if HP were full) |
| `[health:current-percent-short]` | Current % HP if the unit is not at 100%, otherwise Current HP in kilo format | 50% (100.0K if HP were full ) |

# Mana Tags
These work for MP, GP and CP.<br>
Note: The examples are assuming the unit's max mana is 10000, and it's current mana is 5000.<br>

| Tag | Description | Example |
| ----| ----------- | ------- |
| `[mana:current]` | Current MP | 5000 |
| `[mana:current-short]` | Current MP/GP/CP in kilo format | 5.0K |
| `[mana:max]` | Max MP/GP/CP | 10000 |
| `[mana:max-short]` | Max MP/GP/CP in kilo format | 10.0K |
| `[mana:percent]` | Current MP/GP/CP % | 50% |
| `[mana:percent-decimal]` | Current MP/GP/CP % including 1 decimal (100% displays as 100% still) | 50.0% |
| `[mana:deficit]` | Total MP/GP/CP missing (nothing is MP/GP/CP were full) | -5000 |
| `[mana:deficit-short]` | Total MP/GP/CP missing in kilo format (nothing is HP were full) | -5.0K |
| `[mana:current-percent]` | Current MP/GP/CP % if the unit is not at 100%, otherwise Current MP/GP/CP | 50% (10000 if HP were full) |
| `[mana:current-percent-short]` | Current % MP/GP/CP if the unit is not at 100%, otherwise Current MP/GP/CP in kilo format | 50% (10.0K if HP were full ) |


## Experience Tags (Beta3 only)
**[exp:current]** - Displays full current experience  
**[exp:current-short]** - Displays current experience in kilo format  
**[exp:required]** - Displays full required experience  
**[exp:required-short]** - Displays required experience in kilo format  
**[exp:rested]** - Displays full rested experience  
**[exp:rested-short]** - Displays rested experience in kilo format  
**[exp:percent]** - Displays % experience including 1 decimal  

## Misc Tags

**[level]** - Displays current level  
**[company]** - Displays company name  
**[job]** - Displays current job  
**[distance]** - Displays distance to target in yalms  
