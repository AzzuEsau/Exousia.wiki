# Unity Version
Execute the project using **2021.3.9f1**

# Input System
Exousia uses the new unity input system which allow an easier develop of the videogame

## Installation
On **package manager** search for "input system" and install it. _remember change the packages to Unity Registry_

![imagen](https://user-images.githubusercontent.com/70982281/189274129-ac45ac9c-af1b-41be-90d9-0eebb2df6440.png)

## Inputs
The input system require an input file to manage it, this file is divided by:
- **Action maps**: Divide the inputs depending on the required controls like (UI, Movement, etc)
- **Action**: Manage an specific action and map the specific button
- **Action properties**: Select the input properties 

## Input implementatio
### Game Object
The game object must have the **player input** to use it in code

![imagen](https://user-images.githubusercontent.com/70982281/189274749-562c2775-8700-4c9d-aa26-c1abaef30f48.png)


### Code
Inside the code of the game object the code must have some functions to read those values to manage the right interaction

To read an input as a vector:

`public void OnMove(InputAction.CallbackContext value) => _moveInput = value.ReadValue<Vector2>();`


To read a button:

`public void OnJump (InputAction.CallbackContext value) => _jumping = value.ReadValueAsButton();`


# Tilemap

## Tilemap Rules
The tilemap rules let us develop a tilemap just using a brush, Unity decide which sprite will use depending on the rules

To install it go to the Package Manager and install Tilemap Extras

![imagen](https://user-images.githubusercontent.com/70982281/190940320-9b4dbf96-0b98-4fe6-b55b-8d426e66a82c.png)

### Create Rules
The rules are defined by the developer, to only use one block to create a map, to do it do a right click in the Project window and select create a new rule

![imagen](https://user-images.githubusercontent.com/70982281/190942135-96c6dacc-dc9f-456c-b371-88cee925de22.png)

Then we can create any rule we want, as the example

![imagen](https://user-images.githubusercontent.com/70982281/190942178-bf3d7865-9ede-4a1a-bd37-1233b345a632.png)

Where the first srpte is the default image and the defaul sprite (if the rule doesn't match to anything)

![imagen](https://user-images.githubusercontent.com/70982281/190942262-fbf016f0-57a7-4515-9cee-f955cedec973.png)

Then we have a list of rules, we define the rule

![imagen](https://user-images.githubusercontent.com/70982281/190942293-59b73f9b-9017-4a44-a12b-22122da9d729.png)




