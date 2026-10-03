Use to change the visual appearance of a weenie or to create a custom clothing base entry.

# Custom Clothing

The example below modifies a weapon by creating a new clothing base for it.

## Step 1 - Clothing Base

Create a new clothing base in hex. For example, 0x10000938.
You can simply enter 10000938 for clothing base in ACMonsters.

This must not match any existing clothing base in AC, or any other custom clothing base. To verify it doesn't match any in AC, search for it in ACViewer using the CTRL+F shortcut or go to Tools->Find DID and enter it in the search box.

This becomes the id in the json file in the form 0x10000938 and also the json file name in the form 10000938.

## Step 2 - Setup DID

Choose a weapon to modify, and take its setup DID - for example, 0x02001112.
Enter 02001112 for setup did in ACMonsters. 

Effects like acid or lightning are attached to that setup and will carry over. You can use this to your advantage if you wish to have that effect on the weapon.

## Step 3 - GFX Object

1. Find the setup from the previous step in ACViewer, and you'll see it has parts. Weapons usually only have one part, with an index of 0.

2. Click on the little arrow to expand the parts and you'll see that for 0x02001112, there is only one part with an index of 0 and a value of 01003357. This is the hex value of the gfx object for that part. If there were multiple parts, each would have its own gfx object. The gfx objects are called model ids in the json file, and are written in the form 0x01003357.

Enter 01003357 for gfx object in ACMonsters.

## Step 4 - Surface Textures

1. In ACViewer, click on the part, and you'll be taken to the gfx object for that part. 

2. You'll see the gfx object has surfaces (click on the little arrow to expand the surfaces). For 01003357, the hex values for two surfaces will be listed (08001054 and 08001055).

3. These values are not used in the file! Instead, click on one of them (click on 08001054 first) to be taken to the surface. The surface texture listed for it is 0500243D.

This is the hex for that surface texture and corresponds to the current (old) texture. It's the one you want to replace.
Enter 0500243D for the old texture in ACMonsters.

4. Choose a desired (new) surface texture from ACViewer and enter its hex value for the new texture. 
For example, enter 0500234A for the new texture in ACMonsters.

5. Click the add texture button.

6. Do the same for the second surface (which was 08001055).

In ACViewer, use the CTRL+F keyboard shortcut or go to Tools->Find DID, and enter 08001055. This will take you directly to it.

Under surface texture for this surface, you'll see 0500243E (this is the old texture to replace). 

For the old texture, enter 0500243E.
For new texture, enter 0500234B.

Click the add texture button.

7. Click the make clothing button. This will create the json file. To find the file, click the output button on the toolbar at the bottom to open the output folder. The file will be in the clothing folder.

## Step 5 - Add to ACE

Drop the file in the json folder in the custom clothing base mod folder (found in ACE->Mods->CustomClothingBase). There is no need to restart the server - it will load automatically.

Also, you can manually modify the json file again while it's in the json folder, and upon saving it, it will reload. This may throw an error if you made a mistake in the json format (such as a missing comma or brace). If editing the json file manually, all hex values must be in "".