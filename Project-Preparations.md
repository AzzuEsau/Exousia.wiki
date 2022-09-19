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



# Tilemap Rules
The tilemap rules let us develop a tilemap just using a brush, Unity decide which sprite will use depending on the rules

To install it go to the Package Manager and install Tilemap Extras
![imagen](https://user-images.githubusercontent.com/70982281/190940320-9b4dbf96-0b98-4fe6-b55b-8d426e66a82c.png)
