### Permission Nodes
| Node | Description | Default |
|------|-------------|---------|
| vanillatweaks.afkdisplay | Players will have afk status activated | ALL |
| vanillatweaks.coordinateshud.togglehud | Toggle HUD | ALL |
| vanillatweaks.durabilityping.toggle | Toggle durability ping notification | ALL |
| vanillatweaks.killboats | Use kill boats command | OP |
| vanillatweaks.largerphantoms | Phantoms spawned on these players will be affected | ALL |
| vanillatweaks.mobdeathcount.help | Use /mdc help | ALL |
| vanillatweaks.mobdeathcount.start | Use /mdc start | ALL |
| vanillatweaks.mobdeathcount.stop | Use /mdc stop | ALL |
| vanillatweaks.mobdeathcount.reset | Use /mdc reset | ALL |
| vanillatweaks.mobdeathcount.toggle | Use /mdc toggle | ALL |
| vanillatweaks.mobdrops.doubleshulkershells | Shulkers killed by this player will be affected | ALL |
| vanillatweaks.mobdrops.dragondrops | Dragons killed by this player will be affected | ALL |
| vanillatweaks.moremobheads | Mobs killed by this player will drop heads (if killed by a player) | ALL |
| vanillatweaks.multiplayersleep | Players with this permission will count towards threshold | ALL |
| vanillatweaks.netherportalcoords | Use /pcoords | ALL |
| vanillatweaks.pillagertools.toggle | Toggle individual pillager tool settings | OP |
| vanillatweaks.pillagertools.status | View pillager tool settings | ALL |
| vanillatweaks.playergraves | Player will have a grave created | ALL |
| vanillatweaks.playerheaddrops | Players killed by this player will drop heads | ALL |
| vanillatweaks.sethome.sethome | Allow /sethome | ALL |
| vanillatweaks.sethome.home | Allow /home | ALL |
| vanillatweaks.admin | Allow /sha reset <player> | OP |
| vanillatweaks.silencemobs | Allow player to silence mobs | ALL |
| vanillatweaks.spawningspheres.add | Use /ss add | OP |
| vanillatweaks.spawningspheres.remove | Use /ss remove | OP |
| vanillatweaks.spectatortoggle.nightvision | Spectators can toggle the Night Vision effect | ALL |
| vanillatweaks.spectatortoggle.conduitpower | Spectators can toggle the Conduit Power effect | ALL |
| vanillatweaks.tag.givetag | Gives you or a player a tag | OP |
| vanillatweaks.tag.reset | Resets a players it status | OP |
| vanillatweaks.thundershrine.create | Create a Thunder Shrine | ALL |
| vanillatweaks.thundershrine.remove | Removes a Thunder Shrine | ALL |
| vanillatweaks.thundershrine.help | Thunder Shrine help command | ALL |
| vanillatweaks.trackrawstats.clear | Removes the specified scorboard from screen | ALL |
| vanillatweaks.trackrawstats.show | Shows a specific stat to that player | ALL |
| vanillatweaks.trackrawstats.help | TRS help command | ALL |
| vanillatweaks.villagerdeathmessages.death | Get a message when a villager dies | ALL |
| vanillatweaks.villagerdeathmessages.conversion | Get a message when a villager converts | ALL |
| vanillatweaks.workstationhighlights.findworkstation | Allow /findworkstation | ALL |
| vanillatweaks.wrench.redstone | Allows use of the Wrench for Redstone-related blocks | ALL |
| vanillatweaks.wrench.terracotta | Allows use of the Wrench for Glazed terracotta blocks | ALL |

### Parent Nodes
| Node | Description | Default | Children |
|------|-------------|---------|----------|
| vanillatweaks.durabilityping | Gets the durability notification | ALL | vanillatweaks.durabilityping.toggle<br> 
| vanillatweaks.mobdeathcount | Use all /mdc commands | ALL | vanillatweaks.mobdeathcount.help<br>vanillatweaks.mobdeathcount.start<br>vanillatweaks.mobdeathcount.stop<br>vanillatweaks.mobdeathcount.reset<br>vanillatweaks.mobdeathcount.toggle<br> 
| vanillatweaks.mobdrops | Entities killed by this player will be affected | ALL | vanillatweaks.mobdrops.doubleshulkershells<br>vanillatweaks.mobdrops.dragondrops<br> 
| vanillatweaks.pillatertools | Use both commands | OP | vanillatweaks.pillagertools.toggle<br>vanillatweaks.pillagertools.status<br> 
| vanillatweaks.spawningspheres | Use SpawningSpheres commands | OP | vanillatweaks.spawningspheres.add<br>vanillatweaks.spawningspheres.remove<br> 
| vanillatweaks.tag | All tag commands | OP | vanillatweaks.tag.givetag<br>vanillatweaks.tag.reset<br> 
| vanillatweaks.thundershrine | Thunder shrine commands | ALL | vanillatweaks.thundershrine.remove<br>vanillatweaks.thundershrine.create<br>vanillatweaks.thundershrine.help<br> 
| vanillatweaks.trackrawstats | All TRS commands | ALL | vanillatweaks.trackrawstats.toggle<br>vanillatweaks.trackrawstats.show<br>vanillatweaks.trackrawstats.help<br> 
| vanillatweaks.villagerdeathmessages | Get a message for either reason | ALL | vanillatweaks.villagerdeathmessages.death<br>vanillatweaks.villagerdeathmessages.conversion<br> 
