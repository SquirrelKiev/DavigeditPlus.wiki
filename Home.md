Welcome to the Davigedit++ wiki!

installation instructions [here](https://github.com/SquirrelKiev/DavigeditPlus/blob/main/README.md)

Everything is based off events. Essentially, if this happens, trigger everything in the event. For example, on this cannon firing, make the warrior teleport to a location. 
Key terms are an event firing (the thing happening, e.g. picking up a rocket would fire the event OnPickup), 

## Current Features:
* Custom breakable objects
* More control over cannons and rockets
* Triggers and Trigger Hurts (more controllable killzones)
* instantiatable objects. (does not support davigo objects at the moment)
### Filters for said triggers
* * Filter by component
* * Filter by object name
* * Filter giant (part of logic giant)
* * Filter warrior (part of logic warrior)
### A bunch of fun logic entities!
* Logic auto - fires once its component/object is enabled
* Logic counter - keeps track of a number, has a case system, where if the case's value is equal to, less than, or greater than (configurable which check) the counter's value, itll fire the case's event. also allows simple math, namely add, subtract, divide, multiply, as well as a method that sets its value to the giants HP. Also one for setting TextMeshPro text. theres a lot on this one lol
* Logic game - has an event for on the score changing, as well as methods for causing the warrior to win, the giant to win, or the game to tie. 
* Logic relay - Not sure how to describe this well. has a method that when called, fires its own event. a relay. 
* Logic timer - a timer that counts up until reaching a threshold, where itll fire an event and restart (configurable). has methods for setting a new timer interval, pausing, resetting, and setting TextMeshPro text to itself. one for counting up, one for counting down. 
* Logic warrior - allows you to choose which warriors it effects. has events for on warrior death, and on warrior ragdoll. has methods for killing the warrior(s), teleporting them to a location, hurting them, ragdolling them, and respawning them. also acts as a filter. 
* Logic giant - events for on head damaged, on giant death, and on giant respawn. has methods for teleporting the giant, respawning the giant, dealing damage to them, and killing them. also acts as a filter. 