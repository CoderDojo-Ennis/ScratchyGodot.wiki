## Documentation
[Godot 4 ARPG Tutorial by Maker Tech](https://www.youtube.com/playlist?list=PLMQtM2GgbPEVuTgD4Ln17ombTg6EahSLr) Videos 1-3

## Walkthrough

### Player Prefab
1. Open the scene **03-PlayerMovement/PlayerMovement.tscn**
1. Open the 2D view
1. In the Scene panel, right-click and *Add Child Node*, and for the Node Type select *CharacterBody2D*. You can ignore the yellow warning triangle next to the node for now. But press F2 on the node (or right-click and select *rename*) and change the "CharacterBody2D" to "Player"
1. Convert the player node to a *Prefab Scene* by right-clicking the node and selecting *Save Branch as Scene". This will let us edit the player object in isolation, and potentially add more than one of them into the main scene (stage). Click the *Edit Scene* button to begin editing the Player prefab scene.
![image](https://user-images.githubusercontent.com/771847/228661162-79bd8d8f-6738-48b1-8e3c-736596aacc94.png)
1. Right-click the Player node and add a child node with the type *Sprite 2D*
1. In the Inspector panel click on the Texture dropdown and choose *Quick Load* and search for "BlueNinja/Spritesheet"
1. In the Inspector panel *Animation* section change the HFrames to 4 since the sprite sheet has 4 columns. And set VFrames to 7 for the 7 rows.

### Player Movement
Time for some code! 
1. In the Player prefab scene right click the root "Player" node and choose **Attach Node Script**.  In Godot, each node can have one script.  By default it will create a script based on the type of node. In this case it's a CharacterBody2D node, so it's going to create a character basic movement script.  Press **Create** to accept this.
1. The code editor will open with the default script already in place. Unfortunately this won't do us any good, since it's actually the code for a side scrolling platformer character, not a top-down character.  So delete all of the code except for the first line.  The top line says ```extends CharacterBody2D``` This indicates the type of node the script is attached to.

### Player Animation


_**ToDo: Top-down player movement script**_
