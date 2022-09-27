# Scene manager🎭
To begin, it is necessary to have established the scenes of the project, in this case it will be the main menu, control screen, credits, exit and the start of the game. Based on this, we can now create our respective scenes.

![image](https://user-images.githubusercontent.com/60901794/189514428-75cedce3-3121-4fb8-b9f4-5b219aec53fa.png)

We need to create the image and buttons that correspond to the game scene.

![image](https://user-images.githubusercontent.com/60901794/189552280-d59d3b99-3187-4a0a-a4b5-531babc02835.png)

We also need to add a script with its respective functions, which will be in charge of executing scene change actions every time a button is clicked.

![image](https://user-images.githubusercontent.com/60901794/189552430-09b251ef-073d-40ac-9a5c-d367aa2d85a5.png)

The script is added to the scene manager object and the function that will trigger the scene change action is selected.

![image](https://user-images.githubusercontent.com/60901794/189552476-6a0a6c23-4260-46cf-a55a-a9bd747c28d7.png)

# Life bar❤
We need to create a Canvas, which will contain an empty object (LifeBar) and inside this, we will have the 6 images that will represent the total life of the character.

![image](https://user-images.githubusercontent.com/60901794/192415582-e260f5e6-770c-4543-b425-0bca168c551d.png)

Once we have this game objects, we need to locate the images within the map.

![image](https://user-images.githubusercontent.com/60901794/192415924-55547dbb-c03d-4b61-bc7e-e8fbfcb9d49b.png)

It is time to create the script that will handle the operation of our life bar (or hearts of life).

![image](https://user-images.githubusercontent.com/60901794/192422151-61cca901-e4e8-4cfc-b525-bccb9cbc4e3c.png)

We declare the variables that we will use in our script. The `[Serialized]` is used to be able to visualize the variable within unity and to be able to alter it manually and see how it works.

![image](https://user-images.githubusercontent.com/60901794/192422181-71be3d32-dc80-4488-8128-492d759f3902.png)

In this function the variables are initialized and the full hearts are shown because when the game starts, the player's life is full.

![image](https://user-images.githubusercontent.com/60901794/192422534-fd3bcbd7-d65e-4d23-8d00-93f17f19fc35.png)


This function is used to show or hide hearts whenever the life value is altered.

![image](https://user-images.githubusercontent.com/60901794/192423564-3efd3ea0-33a7-4f67-b6fd-1d7f27cd545c.png)

And finally, these are the functions in charge of modifying the value of life, either to increase or decrease it.

![image](https://user-images.githubusercontent.com/60901794/192423735-bb138b4d-e109-4480-a425-74e12a4ab2bb.png)
