# Overview
A tool for updating monsters (i.e., weenies of the creature type), with the ability to do batch updates. It works based on a find and replace principle, so anything that is not updated simply carries over. This means that special properties, such as custom texture map and animation part tables are preserved.

The program supports updating attributes, skills, ratings, armor and resistance mods. Other common properties can also be set (e.g., kill quest, clothing base, treasure profile, and generator properties). 

The spell table can be edited, and spells can be upgraded automatically. The cast chance per spell can be set, with total cast chance displayed.

The program also displays effective and pcap skills for a creature, and how likely a player is to land or evade attacks based on a predefined player profile (currently, this is based on an average max player). A skill calculator is included. 

For convenience, there is support for creating quests, kill tasks, events, simple recipes, portals, and generators, including generators with a specific spawn locations (pasted via /myloc). 

# Single Files
Use the Open File button to load a creature weenie. On each tab, enter values for the desired properties, and click Set. When done, click Save. 

# Batch Updates 
Use the Open Folder button to load any number of weenies whose name contains anything entered in the Name contains field. On a given tab, set the values for the desired properties, and click the Run Batch button. 

The updated files are saved in a separate folder accessed via the Output button.
