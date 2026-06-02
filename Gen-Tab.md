The fields on this tab are optional. Use it to set generator properties inside a creature or create standalone generators with the specified table.

## Creatures as Generators

**Gen Dest**

Defines what happens to the generator when the creature dies (or the standalone generator is destroyed). Set to destroy to delete anything the generator created. This is the recommended option. If set to kill, any creature generated will be killed by misadventure instead of being deleted.

**Gen Time**

Set to day or night, to only generate during the day or night, respectively. Set to event if the generator should only work when an event is active. To use this option, a Gen Event must also be set.

---

**Regen Interval**

How often, in seconds, the generator will try to create something from its table.

**Init Delay**

This only applies to event generators, and sets the delay between activating the event and generating the first spawn. 

---

**Gen Event**
Use only for event generators. Sets the name of the event that must be active for the generator to work.

## Standalone Generators

For convenience, the Gen Table section of the tab can be used to create standalone generators. Also use this to create desired generator tables that can be copy and pasted inside creatures. 

**Template**

Either default or wave, depending on the desired type of generator. The wave generator will spawn creatures in waves, with a new wave only after a previous wave is cleared.

**Top, Scatter Total**

The total number of on top or scatter table entries desired. For example, to create a generator that can spawn 2 things on top, and 2 things in a scatter pattern, enter a value of 2 for both.

**Loc Paste**

A paste of /myloc in the form: 

0x01AC0117 [31.013346 -19.342186 0.005000] -0.763732 0.000000 0.000000 -0.645533

Click on Add Loc to add a generator table entry that will spawn something at that specific location. Use the Clear Locs button to clear all added specific locations and start over.

**Loc Facing**
If desired, use to set the way the generated object is facing (such as N, S, E, etc.). This saves the time required to manually edit the last 4 values of the /myloc paste.






 


