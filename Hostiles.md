# Hostile Types & Behaviors

In brief:   
Hostile types include Guards, Nobles and Rotted.   
Behavioral states include Passive, Hiding, Suspicious, Hostile, Alert.


## Guard   


The spirit of a man-at-arms bound to a suit of armor.   


Guards' cone of vision is divided into three sections: _long distance_, _middle distance_, and _short distance_.


*** 


**Passive:** By default, guards stomp around on patrol or stand watch in their **passive** state. Guards on patrol have a small chance to stop to look at background elements such as paintings for a number of seconds, including hiding elements, as they pass them.    



 If the player is
 1) Within _middle distance_ of the guard's cone of sight, or 
 2) Within _long distance_ of the guard's cone of sight and is illuminated by light, or 
 3) If the guard is within the radius of a sound not caused by another hostile,    


 ... the guard will become **suspicious**.   


 If the player is visible to the guard and within short distance, the guard immediately becomes **hostile.**
***


**Suspicious:** Suspicious guards make another check quickly after becoming suspicious:


 If the player
 1) Is within _long distance_ of the guard's cone of sight and illuminated by light, or
 2) Remains within _middle distance_ of the guard's cone of sight for a duration of two seconds, 

 