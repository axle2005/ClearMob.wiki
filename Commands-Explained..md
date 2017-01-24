## Commands
### Run Command
Takes 1 parameter, a choice between **tileentity** and **entity **. If you select tileentity, it will run a clear of everything in the TileEntityList in the config. if you select entity, it will run a clear of either: Clearing everything on the list (Whitelist mode) or Clearing everything except what is on the list (BlackList Mode). 
Parameters Options: 
-entity (clearmob.run.entity)
-tileentity (clearmob.run.tileentity)
-items (clearmob.run.items)
-xp (clearmob.run.xp)

**Entity**  
Running /clearmob run entity will run the clear using the list in the config. 
Running /clearmob run entity <entityid> will clear only this entity. 

**Tile Entity**  
Running /clearmob run tileentity will run the clear using the list in the config. 
Running /clearmob run tileentity <entityid> will clear only this entity. 

**Items**   
Running /clearmob run items will clear all items currently on the ground.

**XP**  
Running /clearmob run xp will clear all xp orbs currently on the ground.
***


### Dump Command
Takes 1 parameter, a choice between **tileentity** and **entity **. It will dump a list of all loaded entities or tileentities in all loaded worlds, to the console, so that you can use the exact ID it outputs in the config. 

### TPS Command
Outputs current server tps, along with number of entities loaded and number of chunks. 

### Reload Command
Reloads the config. 

