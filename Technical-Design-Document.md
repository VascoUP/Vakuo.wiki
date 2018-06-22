# Technical Design Document

## Game Platform

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The game was targeted for **PC/Windows platform**, but should be easily suited for consoles and other **PC operating systems** as well.

## Game Development

### Development Team

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The game and all its applications were created by members of the group belonging to **MIEIC**.

#### Work division

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The distribution of the tasks to be implemented was not done uniformly by the members of the group, with each element having the following tasks:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**João Silva -** He helped build the scripts related to the player / main character, interconnected all the scenes and menus present in the game and implemented the logic of the game related to enemies

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Margarida Viterbo -** She helped to build the scripts related to the player / main character, helped to interconnect all the scenes and menus present in the game and helped in the implementation of the game logic related to enemies

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Sara Fernandes -**  She implemented the inventory system in the game, developed the system of player lives, created all the existing menus, the introduction of the game, as well as the scene related to the end of it, helped in the implementation of the main logics of play and in the construction of the world

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Vasco Pereira -** He implemented the player's main logic and physics, namely the one related to his movement and attack, developed the mime system and the platform system, implemented a code that allows the use of Bézier curves in the game and built the world visualized in the game
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In addition to the above enumeration, all the general aspects were implemented by the group as a whole.

### Development Environment

#### Development Hardware

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The hardware used to develop the game includes **Linux**, **Windows** and **Mac OS** computers with no specific hardware configurations.

#### Development Software

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All the students used **Unity 3D** to develop **Vakuo**, since it is a game development tool, powerful, easy to understand and use. Version control was handled using **Git** with the repository hosted by **Github**.

#### External Code

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Most of the assets presented on the game were created by the **Design group** and all existing sounds were provided by the **Sound Design team**. Despite this, the group used certain resources or materials belonging to the **Unity library** to create the [river and lake water](https://assetstore.unity.com/packages/vfx/shaders/substances/low-poly-water-gpu-79255) that appears in the game and to create the game world ground with [Bézier curves](https://assetstore.unity.com/packages/tools/bezier-curve-editor-11278). In addition, we used also the [Post Processing Stack](https://assetstore.unity.com/packages/essentials/post-processing-stack-83912) from **Unity**.

## Game Mechanics

### Main Technical Requirements

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The main technical requirement for this game is the algorithm for the mimicry process and for the combat with the enemies. Most other aspects of the game are not as intensive: calculating points, drawing animations, moving characters, etc. Also, as the game progresses we tried to create levels that becomes more difficult without creating balance issues. In this case, as the difficulty increases, increases the number of enemies and therefore increases the number of power ups.

### Architecture

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The project was divided into four modules representing **four different scenes**.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **first module** refers to the main game menu that allows the player to start their game, view the game instructions or close the game.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **second module** refers to the introduction of the game, which presents the premise and history of the game, motivating the player to experience the game.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **third module** is relative to the game itself, being the most important module. In this are implemented all the logic and mechanics of the game, building up there the game world, the intermediate menus and the inventory of the player.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **last module** is referring to the end of the game, which allows the creation of a small scene where it is explained to the player that it fulfilled and finished the game and that soon other levels would be unlocked to be played.

### Game Flow

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The game starts in the main menu where the player can choose to start the game, see the instructions or simply close the application. If the player choose to see the instructions the menu is modified and the player can read the instructions of the game. If he choose to start playing, it is redirected to the game.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In the introduction of the game, the player is presented with the story of the main character and the game itself.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Then begins the game, which starts at the center of the crater, where the impact of the ship with the **Kepner-453c planet**. The player there encounters the native and evil creatures of this planet, who try to attain it and consequently to kill. There the player must try to escape and defend himself, killing the enemies.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After overcoming and combating all his enemies, the player has to go to the platform that is still in the central crater. This is activated through interaction with objects, and the player must enter the cave next to the respective platform and interact with the object there. At the end of the interaction the platform is activated and the player can already use it to reach the top of the crater.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;At the top of the crater before the astronaut begins the friendship with the elephant, he will encounter another enemy, with whom he will have to fight.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After defeating the enemy, he arrives near the elephant and then he starts the mimicry process that will lead to the friendship between them. The mimic is composed of 3 phases, each phase with one level of difficulty, which increases. If the player fails to mime, he will have to interact again with the elephant and consequently start a new process of mimicry. If this is successful, befriend the elephant and it will be collected and saved in his inventory.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After collecting the elephant, the player must again use the platform or throw himself to the lower level, where the game started, having to move to the **mark X** that is on the ground. There he must activate the inventory and choose the elephant so that he can climb to its back and consequently climb to the top of the crater that will take him to the planet’s mountains.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There he must go to the mountain where he will find a new enemy with whom he must fight. If he loses and dies, the player returns to the place where he encountered the elephant, not having to befriend the animal, once he has collected it. If he is successful in combat, it can begin to climb the mountain, where at a certain level it will find a new enemy with whom it will have to fight again, being able or not to be successful. After being successful, this one finds platforms that help him to climb the mountain. If it falls from the platforms or from the mountain itself, he suffers damage and loses lives. At the end of these platforms the player encounters another enemy with whom he has to fight.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Surpassing this enemy, again finds other platforms that take him to the top of the mountain where the turtle is found in a lake. The player will have to interact with the turtle and start the mimicry process. Then the process is the same as the mimicry made with the elephant.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Collecting the turtle, the player must go down the mountain and head for the river, where he will find a group of enemies with a greater attack power. If he win them, he can go to the river and overtake it with the turtle, finishing the game.


### Graphics

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The game was created to be able to adapt to any resolution or dimension of the device to be used when the game is tried.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All the graphical models / assets used were developed by the **Design team**.

### Sound

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All the sounds in the game were created by the Sound Design team. Throughout the game there will be both music playback and sound effect playback. There will be background music playing throughout gameplay and when the player loses the game.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are also sounds associated with animals and the movement of the player.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For the construction of all the sounds present in the game it was necessary to have **15 stingers**, **14 ambient sounds** and **2 kinds of footsteps** resulting in **more than 300 possible sounds**.


### Game Physics

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All physics used in the game are physics belonging to **Unity**.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The main physic of this game is the collision detection. All animals and enemies have collision detection with the main character, the astronaut, in order to determine if the player is close to an animal, in order to befriend him or if he is colliding with an enemy, causing loss of life.

### Game Objects

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All the game objects have already been analyzed in the chapter referring to the **Characters Bible**. However, we will return to enumerate such objects and explain how they act.

#### Astronaut

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The main character of the game is astronaut **Tommy** hired by **NASA** to transport a group of animals to a nearby planet that looks to be a safe harbor for the animal species selected. After a rough landing on the planet **Kepner-453c** all the animals get scattered throughout the planet. **Tommy** as a person with perseverance, so he assigns himself the mission to look for all animals, even knowing that he may encounter unfriendly creatures and will have to overcome various obstacles.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Tommy** has the power to communicate through mimicry with the animals making friendship with them and he still have the ability to attack through 360º jumps that take life of the enemy creatures.

#### Elephant

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **elephant** is an affectionate character, who after the landing of the ship was lost in that unknown planet. Fearful of what the world reserves for him, he runs away, but waits for **Tommy** to find him to become his friend and later to help him overcome some high obstacles so that **Tommy** can continue on his mission and finds all the elephant’s friends.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This character  has no specific ability or attack.

#### Turtle

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **turtle** is also an affectionate character, who after the landing of the ship was lost in that unknown planet. Fearful of what the world reserves for her, she runs away, but waits for **Tommy** to find him to become his friend and later to help him overcome the dangerous river that exists on that planet, so that **Tommy** can continue on his mission and finds all the remaining animals missing.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This character  has no specific ability or attack.

#### Enemy

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The **enemies** have a funny and loving aspect, yet they are evil creatures who do everything to protect their planet from invaders coming from planet **Earth**. To do this, they try to find **Tommy**, the mysterious being who has spread confusion in **Kepner-453c**, they try to chase him and cripple him in order to kill **Tommy***.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The enemy creatures have the ability to attack by colliding with the player, removing their lives.

#### Platforms

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;During the game, the player will find platforms, with the format of rocks. these platforms help the player to reach high places, which can not reach without help or allow him to reach places that can not be reached without using platforms.

#### Interactables

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There is only one interactive object at this point in the game. This is a kind of box that allows to activate the initial platform that allows reaching the top of the crater where the animal is.

#### Power Ups

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The power ups are relative to the player's life additions. These are shaped like hearts and are obtained by defeating enemies.

### Data Management and Flow

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Throughout the evolution of the game, certain player’s states and moments are saved. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Whenever the player loses their lives totally, he returns to the previous checkpoint. If he has already collected an animal, it will remain in his inventory even if the player dies, and he will not need to collect the animal again, since the player's current state and inventory is always stored at the different checkpoints.

## Technical Risk

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The technical risk for this project is quite low and there are only one thing that could hinder this project. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This is related to the fact that some of our group members were unfamiliar with the development platform. We overcame this by ensuring that we let enough time for us to develop the system and tackle any problems early and quickly.