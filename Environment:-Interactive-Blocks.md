

# Interactive elements   


Elements listed on this page have on/off states unless otherwise noted.


## Doors   


Closed state / open state, be able to switch states by direct interaction or through another object like a lever. If possible, the player may "peek" through doors, opening them slightly though risking detection.   


 - **Wooden manor door**   
 - **Wooden castle door**
 - **Stone secret passage door**  
 - **Sewer grate**   
 - **Sewer door**   
 - **Manor window**   


## Pushable elements   


Blocks/elements that can be moved by the player through direct interaction. Do not have on/off states.


 - **Crate** (w/ collision)     
 - **Small bookcase** (w/ collision)  
 - **Rolling library ladder** (w/o collision)


## Elements that affect change to other elements when interacted with   


Linked to other objects in the level, e.g. doors, lights or secret passages.


 - **Secret passage button** (ex. a small button is pressed and a bookcase moves out of the way.)   
 - **Lever**
 - **Pressure plate** (depressed by player, guards, & pushable elements.)
 - **Invisible trigger** (An invisible, no-collide block that triggers a change once the player walks into its space.)

## Elements that shed light   


All objects except street lantern shed light in a radius; width varies by object. Street lantern sheds light in a 90 degree down-facing arc. When player is standing in light any enemy onscreen with vision on the player will detect them. 


All lights except bonfire have an on/off state. The player may extinguish sconces, candles, chandeliers & fireplaces w/ magic.


 - **Enclosed street lantern**, bright light   
 - **Wall sconce w/ torch**, medium light
 - **Enclosed wall sconce**, medium light   
 - **Candle, on table & etc**, dim light  
 - **Chandelier**, radiant light    
 - **Fireplace**, medium light    
 - **Bonfire**, radiant light   


## Hazards


Similar to a pressure plate; if player is standing in a certain spot, then the trap will react.   

 
 - **Spiked pit trap, sewer**. Rubble collapses beneath the player's feet.   
 - **Crude crushing trap, sewer**. Rubble falls from the ceiling.   
 - **Falling trap, manor**. A rug-covered section of floor swings open.   


## Pick-up objects   


Elements that disappear from the environment when interacted with and are tallied in the top-right of the UI.


 - **Notes**. Upon pickup cause an overlay of a gradient & text to briefly appear on-screen. The full text of the note is made available within the game's menus. 
 - **Weaponry**. A certain number are available per level. At collection thresholds, the background art of the lobby will change. At a large collection threshold, the game's ending will change. 
 - **Keys**. Items used in-level to open locked doors.

