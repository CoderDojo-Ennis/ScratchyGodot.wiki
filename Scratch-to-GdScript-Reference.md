This is a reference to help Scratch programmers find the equivalent features using the Godot game engine and the GdScript language

# ![image](https://user-images.githubusercontent.com/771847/229271299-4a84b967-094e-4bbc-bb5c-cdc8e51ffc46.png) MOTION
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271294-b7dce342-f31b-42d9-97ee-1b6cd251c7e8.png) LOOKS
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271291-cf886e76-479c-4e00-87de-94a282d1cb32.png) SOUND
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271285-0de0f6cf-5b7a-4dae-a76e-74417f1b5884.png) EVENTS
<table>
<tr><th> Scratch </th> <th> Godot </th> <th> Details </th></tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229271454-0bae9406-c4ab-4d7d-af05-9d3917cf25b5.png)
 
</td>
<td>

```gdscript
class_name MySprite extends Sprite2D
    func _ready:
```

</td>
<td>Each script will have one _ready() function where you can put things to do at the start</td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272030-6f7fd608-0b9a-4798-a68c-0e3f12504f57.png)

</td>
<td>

```gdscript
if Input.is_key_pressed(KEY_SPACE):
```

</td>
<td>This will be a check in the _process() of the scene or a sprite script</td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272046-324f8f81-e749-4dc5-abed-841c1e17f43b.png)

</td>
<td>

```gdscript
func _input(event):
    if event is InputEventMouseButton and event.pressed:
        if get_rect().has_point(to_local(event.position)):
            print("You clicked the cat!")
```

</td>
<td>

There are lots of ways to do this depending on how specific you need to be.

[How to detect a click on a Sprite in Godot (EASY) - YouTube](https://www.youtube.com/watch?v=tzzKclUNvns)

</td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272062-26acb07b-d1dc-4c32-b7d6-0c5c354eb6dd.png)
 
</td>
<td>

```gdscript
```

</td>
<td></td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272069-bfdb77f3-7436-443b-8679-b7a924de8529.png)
 
</td>
<td>

```gdscript
```

</td>
<td></td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272076-cd981f88-2bfa-4e92-b232-ecf7f166832a.png)
 
</td>
<td>

```gdscript
func _ready() -> void:
  Events.PlayerScored.connect(OnPlayerScored)

func OnPlayerScored(points):
  print("Player got " + str(points) + " points!")
```

</td>
<td>This requires the signal being added to the Events global script</td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272081-ca935b19-7c84-43b4-929f-487bc98099a1.png)
 
</td>
<td>

```gdscript
Events.PlayerScored.emit()
```

</td>
<td>This requires the signal being added to the Events global script</td>
</tr>
<tr>
<td>

![image](https://user-images.githubusercontent.com/771847/229272098-d743b281-19a4-408b-af17-c56864e8fc97.png)
 
</td>
<td>

```gdscript
Events.PlayerScored.emit()
await Events.ScoreUpdated
```

</td>
<td>This requires two signals being added to the Events global script. One for the event you’re sending, and one for the one you want to wait for</td>
</tr>

</table>

# ![image](https://user-images.githubusercontent.com/771847/229271143-d2c968fd-0816-4ad8-aa82-9671ac695fab.png) CONTROL
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271273-ab4c927a-6d86-478c-a96c-727f1ca0226a.png) SENSING
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271263-a2c45c20-226b-4791-8d3e-03d90bcc28f3.png) OPERATORS
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271252-4b4dac6f-9a27-4c4b-91ef-8e8c8a767850.png) VARIABLES
*Coming Soon*

# ![image](https://user-images.githubusercontent.com/771847/229271233-a8719b80-c358-4146-b353-56a1da019402.png) MY BLOCKS
*Coming Soon*
