## Commands

### Grant Stages
**`/norestages grant global <stage>`**  
Description: Grants a world a Global Stage                                                                       
Example: `/norestages grant global my_pack:hardmode`

**`/norestages grant local <player> <stage>`**  
Description: Grants a local stage to a Player                                                                      
Example: `/norestages grant local Steve my_pack:iron_tools`
***

### List Stages
**`/norestages list global`**  
Description: List active global stages                                                       

**`/norestages list local <player>`**  
Description: List local stages for a player                                                                                     
***

### Revoke Stages
**`/norestages revoke global <stage>`**  
Description: Revoke a global stage                                                                               

**`/norestages revoke local <player> <stage>`**  
Description: Revoke a local stage from a player                                                                               
*** 

### Reset Progress
**`/norestages reset global`**  
Description: Reset all global NoreStages progress                                                                               

**`/norestages reset local <player>`**  
Description: Reset local NoreStages progress for a player                                                                               
*** 

### Misc
**`/norestages reload`**  
Description: Reloads NoreStages data from those datapacks                                                                               
*** 

### FTB Quests Integration
**These commands are only useful when FTB Quests is installed**                                              

**`/norestages ftb trigger quest <quest_id> <stage>`**  
Description: Make a quest completion grant a NoreStages stage                                                                               

**`/norestages ftb trigger chapter <chapter_id> <stage>`**  
Description: Make a chapter completion grant a NoreStages stage                                                                               

**`/norestages ftb gate quest <quest_id> <stage> [scope]`**  
Description: Gate a quest behind a stage                                                                               

**`/norestages ftb gate chapter <chapter_id> <stage> [scope]`**  
Description: Gate a chapter behind a stage                                                                               
**[scope] can be `local` or `global`. If omitted, default is `local`**
*** 

### Debug Commands
**Debug commands can be enabled or disabled in the config**                                              
When enabled these commands are available:
```/norestages debug global
/norestages debug player <player>
/norestages debug entity <entity>
/norestages debug spawns
/norestages debug spawns here
/norestages debug spawns stats
/norestages debug spawns stats reset
/norestages debug loot
/norestages debug events
/norestages debug quests <player>
/norestages debug ftb
```   
These are intended for pack development and troubleshooting.                                                                      
