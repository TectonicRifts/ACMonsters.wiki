Use this tab to create standalone portals. 

**Quest Name and Quest Restrict**

Enter a name to either stamp a quest on entering the portal, or to quest restrict the portal. 

* If a name is entered, but quest restrict is not checked, the portal will stamp a quest on entry (sets string property 33).

* If a name is entered and quest restrict is checked, the portal will instead be quest restricted (sets string property 37).

**Loc Paste**

A paste of /myloc corresponding to the destination of the portal in the form:

0x01AC0117 [31.013346 -19.342186 0.005000] -0.763732 0.000000 0.000000 -0.645533

**Loc Facing**

Optionally, use to set the way the player is facing when they leave the portal (such as N, S, E, etc.). This saves the time required to manually edit the last 4 values of the /myloc paste.

**Min Level**

The minimum player level required to enter the portal. When left blank, there is no level restriction. 

**Use on Click**

By checking this, the player will no longer be able to walk through the portal, and instead has to use it (e.g., by double clicking) to enter. This is useful to prevent accidentally taking a portal.
