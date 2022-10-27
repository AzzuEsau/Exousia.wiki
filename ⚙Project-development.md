# 🎭Scene manager
To begin, it is necessary to have established the scenes of the project, in this case it will be the main menu, control screen, credits, exit and the start of the game. Based on this, we can now create our respective scenes.

<img src="https://user-images.githubusercontent.com/60901794/189514428-75cedce3-3121-4fb8-b9f4-5b219aec53fa.png" width="400"/>

We need to create the image and buttons that correspond to the game scene.

<img src="https://user-images.githubusercontent.com/60901794/189552280-d59d3b99-3187-4a0a-a4b5-531babc02835.png" width="300"/>

We also need to add a script with its respective functions, which will be in charge of executing scene change actions every time a button is clicked.

<img src="https://user-images.githubusercontent.com/60901794/189552430-09b251ef-073d-40ac-9a5c-d367aa2d85a5.png" width="400"/>

The script is added to the scene manager object and the function that will trigger the scene change action is selected.

<img src="https://user-images.githubusercontent.com/60901794/189552476-6a0a6c23-4260-46cf-a55a-a9bd747c28d7.png" width="500"/>

# 👤Player

The player is divided in many object, each part is responsable for some work in the player.

<img src="https://user-images.githubusercontent.com/70982281/193160547-af432c79-3853-46e4-8b97-314e468b707a.png" width="350"/>

The player script is the manager of all the components of the player and it's the responsible for the connection between them. 

## 🎮Player movement

The player movement manage the input and move the character if the input say so.

The script use many variables filled by the **Player script** which connect and manage all the player scripts

![imagen](https://user-images.githubusercontent.com/70982281/193160748-ca896874-2b76-4ce7-83b6-446f1ac724e9.png)

Those variables are used on the Player to call the movement on each update. 

![imagen](https://user-images.githubusercontent.com/70982281/193729081-b163dd8d-0c94-4613-a236-75574ae7c4fb.png)

The script checks if the player is alive, then send execute the movement using 4 functions:
- Run: Moves the player if the input return a value.
- Gravity: Modifies the fall velocity depending on the return of the space input.
- ResetJumps: Allows the player jump if the player is able to jump.
- Jump: Applies the jump if the ResetJump allow it.

Each function executes diferents actions depending on the target, also the script has a region for key dectection to get the input of the player.

In order to create the visual animation of the character's movement. First it is required to create the sprites and cut them within Unity.

<img src="https://user-images.githubusercontent.com/60901794/197659326-cd2ca2b3-b89a-4440-8e08-85e19da02ea3.png" width="600"/>

The animation must be created, automatically it also generates the corresponding controller

<img src="https://user-images.githubusercontent.com/60901794/197660000-913b10ff-f1d4-4a4c-be79-1441834f7700.png" width="500"/>

When creating the animation, it is necessary to paste the sprites that will be displayed when moving the character.

![image](https://user-images.githubusercontent.com/60901794/198207197-932a5286-596b-4d02-b670-d376a5e7cad9.png)

Then we will create the animation tree, with the connection of states to which our character will go. We will also require parameters, this to connect the code with our animation in a visual way.

![image](https://user-images.githubusercontent.com/60901794/198207930-115629d2-9e21-4973-9cc2-0170c9686dd3.png)

Finally through the code is that we will connect the actions with the animation image of the character.

<img src="https://user-images.githubusercontent.com/60901794/198209436-89a5272c-cdc7-49d1-8476-7cd5a5b08d37.png" width="600"/>

## ❤Life bar
We need to create a Canvas, which will contain an empty object (LifeBar) and inside this, we will have the 6 images that will represent the total life of the character.

<img src="https://user-images.githubusercontent.com/60901794/192415582-e260f5e6-770c-4543-b425-0bca168c551d.png" width="230"/>

Once we have this game objects, we need to locate the images within the map.

<img src="https://user-images.githubusercontent.com/60901794/192415924-55547dbb-c03d-4b61-bc7e-e8fbfcb9d49b.png" width="700"/>

It is time to create the script that will handle the operation of our life bar (or hearts of life).

<img src="https://user-images.githubusercontent.com/60901794/192422151-61cca901-e4e8-4cfc-b525-bccb9cbc4e3c.png" width="500"/>

We declare the variables that we will use in our script. The `[Serialized]` is used to be able to visualize the variable within unity and to be able to alter it manually and see how it works.

<img src="https://user-images.githubusercontent.com/60901794/192422181-71be3d32-dc80-4488-8128-492d759f3902.png" width="400"/>

In this function the variables are initialized and the full hearts are shown because when the game starts, the player's life is full.

<img src="https://user-images.githubusercontent.com/60901794/192425295-239fd779-ec64-4001-8c1a-617122e55b3a.png" width="450"/>

This function is used to show or hide hearts whenever the life value is altered.

<img src="https://user-images.githubusercontent.com/60901794/192423564-3efd3ea0-33a7-4f67-b6fd-1d7f27cd545c.png" width="350"/>

And finally, these are the functions in charge of modifying the value of life, either to increase or decrease it.

<img src="https://user-images.githubusercontent.com/60901794/192423735-bb138b4d-e109-4480-a425-74e12a4ab2bb.png" width="350"/>

## 💖Player Healt

The player use the healt of the Entity Class, but it's ligated to the canvas, to show the player the life of his character uploading the life each cicle of the game.

The code is managed by the Player Class. 

# 💀Enemies IA
We use a simple IA for the enemies, the main idea is create a detection range to the enemy to detect the player, if the player is near by the enemy it will follow him to hurt him.

The code is splited by inheritance, depending on:
- Entity
- Enemy
- Enemy type (Flying enemy or Grounded Enemy)

Each code work together to define the enemy behavior
The enemy part manage the detection range and the player detection, aslo manage the hurt method which can be modify by the childs to hurt in specific way

The enemy Type defines the movement, of the enemy.

The movement is lineal, meaning the enemy just go to the player position, depending on the enemy phisics, it's easy to stuck an enemy by the IA.

All the enemies types must implement the movement type overwriting the Move fucntion form the *Enemy* as the grounded Enemy.

![imagen](https://user-images.githubusercontent.com/70982281/197417404-492e13af-f86a-4c15-b9ea-b96686bf94f5.png)

