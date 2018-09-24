# 1. Open Unity
## You should see a screen like the following: 
![](http://www.livnadream.com/ImagesFor552/unity1.JPG)
If you do not: In the top right, select Open, Go to the folder where you cloned the code from github(i.e. something like CSCE552/GameProject/(This is all the stuff from github)) then choose Select Folder (If it gives you the Select Folder option then it knows you are in a folder that contains a unity project if this option does not come up make sure your in the correct folder where you cloned the code to)
# 2. You should see something like the following: 
![](http://www.livnadream.com/ImagesFor552/unity2.JPG)
# 3. Brief Overview of all the items on the screen:
### Accessing the Asset Store:
![](http://www.livnadream.com/ImagesFor552/assetstore.jpg)
### Finding Objects in the Scene: 
![](http://www.livnadream.com/ImagesFor552/hierarchy.jpg)
### Editing Objects in the Scene(Translations):
![](http://www.livnadream.com/ImagesFor552/editingTools.jpg)
### Finding Scripts/Animations/Scenes/etc:
![](http://www.livnadream.com/ImagesFor552/fileexplorer.jpg)
### Seeing what all is attached to an item in the scene(i.e. scripts, colliders, etc):
![](http://www.livnadream.com/ImagesFor552/inspector.jpg)
### Running the Game:
![](http://www.livnadream.com/ImagesFor552/play.jpg)

# Creating a new Script
(There is multiple ways to do this, I am going showing you one)
### 1. Double click the "Scripts" folder. (you should see 5 others files inside here) 
### 2. Right click inside the window, at the top hover over "Create" then select C# Script, you will then need to name it please name accordingly. 
### 3. Double click your new file, This should open up visual studio unless you have another program set to open C# files in. 
## It Should Look something like follows:
![](http://www.livnadream.com/ImagesFor552/unity3.JPG)
## Overview of this screen:
![](http://www.livnadream.com/ImagesFor552/unity4.JPG)
### RED Arrow : 
Declare any variables needed here. 
### YELLOW Arrow : 
Initialize any declared variables here AND write anything that only needs to be done when the scene is first loaded or this item is first loaded into the scene/Call any functions that only need to be done as mentioned above.
### GREEN Arrow : 
This is where collision detections would be. Anything that needs to be done every frame needs be inside this function. (i.e. for a puzzle this is where you would check to see if it is activated/completed)

# Adding Objects into the Scene
The main important part to note is only add prefabs. if you add just models you will get black things with no material on them. So from the file explorer you can go into scenes->abandoned_asylum->prefabs. You can use any of these in your rooms. As well as other assets found on the store just make sure its a prefab. 

# Switching Between Scenes
## 1. In the file explorer double click Scenes
## 2. You should seee the folder Abandoned_Asylum and 3 Menus ControlsMenu, MainMenu, and OptionsMenu 

You can click on any of these and see where they are currently I added some temporary things there for now. I.e. if you select the main menu, then select play it will load the main menu and you will be able to start the game. All navigation is most likely not complete on the menus yet BTW. 
If you select the options menu and would like to go back to the main scene to continue editing then just select the abandoned asylum folder then select Asylum. 

# Adding a Puzzle
## You have a safe prefab you want to use for your puzzle. 
## 1. Navigate to that prefab in the file explorer. 
## 2. Drag it into the scene, place it where you want it. 
## 3. With the safe selected it is # **VERY IMPORTANT** to do these steps: 
You must Tag the item as a puzzle. Once it is selected the Inspector window will show a bunch of items. At the very top of that window you will see the name of it, then in bold Tag with a dropdown. Select Puzzle. Then Create a script for your puzzle and it MUST inherit from the puzzle class. This allows for the user interaction done in the character controller to let your puzzle know, it has been activated or completed. 
## Below is an example(No this is not my actual puzzle just an example): 
I have decided to make a PC monitor a puzzle and I am in charge of puzzle 9 and 10. 
I am going to go into the scripts folder, and into the Puzzles folder(If you do not have this fetch master) Then navigate to the puzzle folder corresponding to the puzzle your creating: Then create a script here and name is Puzzle9. In the file: you will see `public class Puzzle9 : MonoBehaviour {` change MonoBehaviour to Puzzle so that you will have `public class Puzzle9 : Puzzle {` on line 5. this will allow you to write the following in the update function,

`if(puzzleActivated)`
`{`

`}`
`foreach(Piece piece in puzzlePieces)`
`{`

`}`

Check out the Puzzle Script to see what all it contains. This makes it to where we are not having to look for each individual puzzle and piece in the character controller to see if it was interacted with and also so we do not have to include that check in every single puzzle/piece script's update function. 
Now: I am going to go back to unity after saving my changes to the script, I am going to select that PC monitor again and I am going to drag that script onto the inspector window(or press Add Component->Scripts->puzzleX). 
Now you are going to see something like the following: 

***

![](http://www.livnadream.com/ImagesFor552/unity5.JPG)

***

Here is where you can declare the number of pieces this puzzle is going to contain. I am going to say 2 just for the example. You enter how ever many pieces you intend for the user to have to find in order to complete the puzzle. Once you type that number in you will see that number of elements appear below size. Once you create each of those pieces, you DRAG the object that is considered the piece from the **Hierarchy Window** into this box. I will go over adding pieces next. However, if the keyboard and cup are the pieces it would look like the following for this window:
![](http://www.livnadream.com/ImagesFor552/unity6.JPG)
![](http://www.livnadream.com/ImagesFor552/unity7.JPG)

***

# **_I AM ANOTHER IMPORTANT PART THAT YOU CANNOT MISS OR YOU KNOW THINGS WILL BE WEIRD..._**

***

You will notice in the Puzzle script that there is an object called positionObject. If you play the game as is, and select the statue no matter where you are in the scene you will notice it takes you to the front of the statue no matter what. You will need to add this for your puzzle as well. and it is really simple to do. Decide where it makes sense for the user to be looking in order to fully see the puzzle they have just activated, for my PC Monitor example it would make sense for the user to be standing in front of the computer. 

***

Go to the Unity window, navigate to where your puzzle is (or double click it in the hierarchy menu) in the top toolbar select GameObject->Create Empty. Name this something relevant so for my example P9Position. If you collapse everything in the hierarchy menu you will see PuzzlePositions, Puzzles and Pieces. Drag your newly created empty game object into the PuzzlePositions folder. (just for organization) then with the game object selected in the inspector window select "Add Component" Then search for Box Collider and select it. You will now see a nice little green box :) Move this to where you believe the player should be looking when they have selected your puzzle. You will have to play around with this some and test till it is right. The player is going to move to this position when the puzzle is selected and rotate based on the rotation set on the box you just created. You do not have to worry about the up and down looking so much because the user will be able move that with the mouse. The main concern is if I want the user to be looking at the PC I dont want them select the puzzle then be facing the opposite wall. Make sense? However before you go trying test it, you have to associate it with the puzzle itself, so select the puzzle, then drag the puzzleposition you just created from the hierarchy into the Position Object slot in the inspector window of the puzzle. 

# Adding a Piece
## You have a key prefab you want to use for your piece. 
## 1. Navigate to that prefab in the file explorer. 
## 2. Drag it into the scene, place it where you want it. 
## 3. With the key selected it is **VERY IMPORTANT** to do these steps: 
You must Tag the item as a piece. Once it is selected the Inspector window will show a bunch of items. At the very top of that window you will see the name of it, then in bold Tag with a dropdown. Select Piece. Then Create a script for your piece and it MUST inherit from the Piece class. This allows for the user interaction done in the character controller to let your piece know, it has been found/selected by the player.
## Below is an example: 
I have decided to make the keyboard a piece for my PC Puzzle.
I am going to go into the scripts folder, and into the Puzzles folder(If you do not have this fetch master) Then navigate to the puzzle folder corresponding to the puzzle your creating: then navigate into the pieces folder. Then create a script here and name it whatever you wish im going to do keyboardP9. In the file: you will see `public class keyboardP9 : MonoBehaviour {` change MonoBehaviour to Piece so that you will have `public class keyboardP9 : Piece {` on line 5. this will allow you to write the following in the update function,

`if(found)`
`{`

`}`

The piece script currently will make the item disappear when it is ran into by the player, this will most likely change to when the piece is selected the inventory will open show that piece there then remove the item from the scene. 
Now: I am going to go back to unity after saving my changes to the script, I am going to select that Keyboard again and I am going to drag that script onto the inspector window(or press Add Component->Scripts->keyboardP9). 

Now that this piece is created I am going to select Keyboard (1) from the hierarchy window, and drag it into one of the PC Monitors puzzle piece element spots. 

# For Both Pieces and Puzzles: 
You will need to add Box Colliders to the object so that the cursor knows when to turn green to indicate it is an interactable object. If you select the statue or the small temp cube i put in the scene to be a example piece, you will see a bunch on it to make it as accurate as possible. Does not need to be perfect.

# Other Notes:
## If you are using an object ALREADY in the scene as a puzzle- DO NOT MOVE IT INTO THE PUZZLES FOLDER OF THE HIERARCHY   lol it will most likely break the scene. I.e. the statue is a temporary puzzle but it is not in the puzzle folder because it is already in the scene. However, the cube (the piece) is an added object that is not built into the scene, so it is in the piece folder of the hierarchy. 