All fields on this tab are optional. If a field is left blank, its current value in the file (if any) will carry over. The list below covers only some of the properties that can be set on this tab and is not comprehensive.

---

**Kill Quest**

Name of the kill task associated with that creature.

---

**Edge Slide**

Creature no longer falls off cliffs. Sets both physics state and edge slide (int 93, bool 42).

**NPC Like Object**

Makes the creature look like an object when assessed. Sets AI immobile, don't turn or move when giving, and NPC looks like object to true (bool 52, 82, 83).

**Life, Item, and Shield Hollow**

The creature's attacks ignore life magic protection spells, item magic banes, or equipped shields, respectively.

**Debuff Immune**

The creature becomes immune to non-projectile magic (including life and creature debuffs).

**No Corpse**

The creature does not leave a corpse on death.

**Allow Give**

Used for NPCs. It allows the player to give items to the creature.

---

**XP Override**

The amount of experience the creature is worth. If level is set, click on the Find XP button to fill in the standard XP value for that level. These come from the xp_by_level.txt file.

**Lifespan**

The amount of time (in seconds) before the creature disappears from the world.

**Faction Bits**

Use when creatures should be able to fight each other. Set it to mark the creature as a member of a faction. The creature will attack any other that does not have the same faction bits. For example, set some to 8 and others to 16.

---

**Wield and Death Treasure**

The treasure profiles that determine what a creature will wield and drop on death, respectively. 

---

**Health Rate**

The amount of health the creature will regenerate over time (on heartbeat, by default, every 5 seconds). It is possible to set this to a negative value to make the creature lose health over time and eventually die.

**Visual Awareness**

The range at which the creature will detect and attack the player (or another creature, if faction bits are set).  
