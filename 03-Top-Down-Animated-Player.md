## Documentation
[Godot 4 ARPG Tutorial by Maker Tech](https://www.youtube.com/playlist?list=PLMQtM2GgbPEVuTgD4Ln17ombTg6EahSLr) Videos 1-3

[Godot Documentation](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html)

## Walkthrough

![walkcrop](https://user-images.githubusercontent.com/771847/228681787-c9a0c5a1-2f53-4ab2-8d23-8ec80ed7ec98.gif)

### ⚒️ Setup

This GIT repository has an example project, full of game assets to get you started. We'll download it and install it as a Godot project.

1. Download the source code from [this project's GIT repository](https://github.com/CoderDojo-Ennis/ScratchyGodot/archive/refs/heads/main.zip)
1. Save it somewhere that's easy to get to and remember. Something like ```C:\Godot\```
1. Open Godot and press the ![image](https://user-images.githubusercontent.com/771847/229192302-9e8dc7e9-7c68-4a26-b63e-8431a5afe08b.png) button on the top right
1. Press the *Browse* button next to the *Project Path* Select the zip file that you saved above
1. Press the *Browse* button next to the *Project Installation Path* and use the *Create Folder* button and enter the name *scratchy*, and then press *Select Current Folder*
1. Press *Import and Edit*

    ![image](https://user-images.githubusercontent.com/771847/229193893-a4c87641-929d-4cfc-a2f0-56f2396197e3.png)


### 🚶 Player Prefab
1. Open the scene **03-PlayerMovement/PlayerMovement.tscn**
1. Open the 2D view 
![image](https://user-images.githubusercontent.com/771847/229194910-c36d0c71-c07b-46ef-8dea-84b8c20ca9dd.png) and you should see a blank stage background.

1. In the Scene panel, right-click and *Add Child Node*
    
    ![image](https://user-images.githubusercontent.com/771847/229197490-52b3ec69-b8ab-41b4-bb49-7b6bdf04c6ff.png)
    
    and for the Node Type select *CharacterBody2D*. You can ignore the yellow warning triangle next to the node for now. But press F2 on the node (or right-click and select *rename*) and change the "CharacterBody2D" to "Player"
1. Convert the player node to a *Prefab Scene* by right-clicking the node and selecting *Save Branch as Scene". This will let us edit the player object in isolation, and potentially add more than one of them into the main scene (stage). Click the *Edit Scene* button to begin editing the Player prefab scene.
    ![image](https://user-images.githubusercontent.com/771847/228661162-79bd8d8f-6738-48b1-8e3c-736596aacc94.png)
1. Right-click the Player node and add a child node with the type *Sprite 2D*
1. In the Inspector panel click on the Texture dropdown and choose *Quick Load* and search for "walk" and choose one of the NinjaAdventure characters
1. In the Inspector panel *Animation* section change the HFrames to 4 since the sprite sheet has 4 columns. And set VFrames to 4 for the 4 rows.

    You should now see one of the 16 sprite frames in the 2D view.

    ![image](https://user-images.githubusercontent.com/771847/229198784-e9f0c864-313f-48cc-8429-62b92dd2e6f1.png)


### ▶️ Player Movement
Time for some code! 
1. In the Player prefab scene right click the root "Player" node and choose **Attach Node Script**.  In Godot, each node can have one script.  By default it will create a script based on the type of node you have selected. In this case it's a CharacterBody2D node, so it's going to create a character basic movement script.  Press **Create** to accept this.
1. The code editor will open with the default script already in place. Unfortunately this won't do us any good. The default Godot player script is for a side scrolling platformer character, not a top-down character.  So delete all of the code except for the first line.  The top line says ```extends CharacterBody2D``` This indicates the type of node the script is attached to.
1. Our code is going to have 2 functions. The _ready function runs when the Player prefab is added to the stage.  And the _physics_process function runs 30 times per second.  This is how they compare to a scratch script:

    ![image](https://user-images.githubusercontent.com/771847/228667099-9a0f765b-4c3d-4fa6-b229-1fce0c19460b.png)
    ```gdscript
    extends CharacterBody2D

    func _ready():
        pass

    func _physics_process(delta):
        pass
    ```

1. We'll make a function to process the keyboard input and move the player.  We'll also need to declare a Speed variable for the movement, and in the _physics_process() function we'll call the input function, and then call ```move_and_slide()``` to let the physics engine do it's job. When we add these to our script it should look like this:

    ```gdscript
    extends CharacterBody2D

    @export var speed: float = 50

    func _ready():
        pass

    func _physics_process(delta):
        handleInput()
        move_and_slide()

    func handleInput():
        var moveDirection: Vector2 = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
        velocity = moveDirection * speed
    ```

    If you play the *PlayerMovement* (stage) scene, you can move your player using the arrow keys with the stage background. But they're just sliding around. We'll animate in the next step.

### ⬅️➡️⬆️⬇️ Create Directional Walk Animations

1. In the *Player* prefab scene (without the stage background), right click the *Player* root node and add a child with the type *AnimationPlayer* the same as we did last week in *02  Animation Player"
1. We'll create 4 animations. One for each of our walk directions. And each will have 4 sprite frames.  Start by creating an animation by pressing the 
![image](https://user-images.githubusercontent.com/771847/229200856-6751fed9-a141-4b36-ac35-1de2d5b7dd3e.png)
button, choosing *New* and naming it "WalkDown".
1. On the *Snap Seconds* input at the bottom right, enter 0.25.  Our animation is 1 second long, and we want to have 4 frames in that second. So it's 0.25 seconds per frame.
    
    ![image](https://user-images.githubusercontent.com/771847/229200975-cb35ab83-e159-4b93-bc26-cc4b86fdfb8e.png)

1. Select the Sprite2D in the scene, and in the inspector's Animation section click the key next to *Frame Coords* with X and Y both set to 0. We DONT want bezier curves for spritesheet animations.
1. Notice that Godot incorrectly changed the X to 1.  Change this back to 0, and change the Y value to 1 instead. Press the key again. Repeat this step keeping X at 0 and for Y values up to 3.
1. You should now see your 4 frames in the animation window. Each spaced 0.25 seconds apart.
1. Make sure the *Looping* 
![image](https://user-images.githubusercontent.com/771847/229203453-fc6eaf31-e952-49cc-96ef-17e1edc3627a.png)
 button is turned on
1. Click the *Animation* button that we used to create the animation, but this time select *Duplicate* and enter the name "WalkUp"
1. Click on the 1st frame, and in the Inspector panel change X from 0 to 1. Do the same for the 3 other frames.
1. Repeat the previous 2 steps for "WalkLeft" and "WalkRight". Use X=2 for the left frames, and X=3 for the right frames

### 🧭 Play the Correct Directional Animation

1. Click on the **Script** button at the top to switch from 2D to Script mode.
1. At line 4 of the script add this 
    ```gdscript
    @onready var animationPlayer = $AnimationPlayer
    ```
    This will make it so that our Player node that the script is attached to can interact with the AnimationPlayer inside of it.  We use the $ to signify that this is the name of a child node.

1. Add a function that will play the correct animation based on the player's movement velocity. Like this:
    ```gdscript
    func updateAnimation():
        if velocity.length() == 0:
            animationPlayer.pause()
        elif velocity.x < 0:
            animationPlayer.play("WalkLeft")
        elif velocity.x > 0:
            animationPlayer.play("WalkRight")
        elif velocity.y < 0:
            animationPlayer.play("WalkUp")
        else:
            animationPlayer.play("WalkDown")
    ```
1. Call that function inside the _physics_process function which should now look like this
    ```gdscript
    func _physics_process(delta):
        handleInput()
        move_and_slide()
        updateAnimation()
    ```