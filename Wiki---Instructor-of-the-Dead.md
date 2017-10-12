# The Instructor of the Dead

Ahmed Almansor  
Caleb Tenney  
David Yates  
Harkaranjeet Singh  
Jagvir Sodi  

# Gameplay References:

## 2d “Run-n-Gun” style
NES game “Contra”  
https://www.youtube.com/watch?v=k7vcUei5u2E  
Arcade game “Metal Slug”  
https://www.youtube.com/watch?v=3Lw1ZJYRaO4  
## Adventure Style
Playstation game “Castlevania: Symphony of the Night”  
https://www.youtube.com/watch?v=S8dUbR597C0
## Platforming Style
Super Nintendo game “Donkey Kong Country”  
https://www.youtube.com/watch?v=OuZO4qCLY4o

## Scope  
The Instructor of the Dead will be a 2d platforming game where players assume the role of Dr. Liu in his quest to save the zombie students that are plaguing the school.  Players will defeat enemy students while trying to stay alive and make it to the end of the stage.  Upon getting to the end of the stage, the players “win.”

# Requirements

## Gameplay Requirements
Movement, jumping, abilities that allow progress through the level  
*ID:GPR1*
### Movement  
* *Description:* Allows the player character to move through the level.  A, D keys to move the character left, right respectively.  
* *Rationale:* Players need to be able to move around.  
* *Dependencies:* None.  

*ID:GPR2*
### Jumping
* *Description:* Makes the character jump, with optional double-jump.  Jump with space-bar
* *Rationale:* Players will need to jump over enemies/obstacles  
* *Dependencies:* GRP1  

*ID:GPR3*
### Shooting
* *Description:* Shoots a projectile in the direction the character is facing.  Shoot with the enter key.  
* *Rationale:* Players will use shooting to defeat enemies in the game.  
* *Dependencies:* GRP1

*ID:GPR4*
### Aiming
* *Description:* Shoots a projectile up when shooting.  Aim with w for up.
* *Rationale:* Players will need to shoot objects and enemies above them.
* *Dependencies:* GRP1, GRP3

*ID:GPR5*
### Enemy characters
* *Description:* Enemies that will attempt to impede the player character.  
* *Rationale:* Players will have to overcome enemies as part of the challenge of the game.  
* *Dependencies:* None

*ID:GPR6*
### Collision
* *Description:* When a player and an enemy collide, or an enemy and the projectile collide, cause damage to the afflicted parties.  
* *Rationale:* Players will take damage when contacting the enemy, and enemies will take damage when hit by a projectile.  
* *Dependencies:* GPR3

## UI Requirements
How the game will represent information to the player
*ID:UIR1*
### Main Menu
* *Description:* Main Menu will allow the user to choose new game, stage select, mobile bonus, or quit the game.
* *Rationale:* Player will need to be able to navigate to the desired screen of the game.
* *Dependencies:* None

*ID:UIR2*
### Intro Cinematic
* *Description:* Intro cinematic sets the purpose for the game.
* *Rationale:* The intro will show the player the goal for playing the game.
* *Dependencies: UIR1.

*ID:UIR3*
### Stage Select
* *Description:* Allow player to select a specific stage.
* *Rationale:* Players should be allowed to choose a specific stage to play.  Also can be used for debugging purposes.
* *Dependencies:* UIR1

*ID:UIR4*
### Mobile Bonus
* *Description:* Allow player to enter the code obtained from mobile app.  Please refer to ____ for more information.  
* *Rationale:* Allows access to the gameplay bonus provided by the mobile app.  
* *Dependencies:* UIR1, ____

*ID:UIR5*
### In-game HUD
* *Description:* Shows current in-game information to the player such as health, currency, etc.
* *Rationale:* Gives players ways to view public gameplay information.  
* *Dependencies:* ___

*ID:UIR6*
### Gameover Screen
* *Description:* Shows a splash screen that the gameplay has ended.  Leads back into the main menu.  
* *Rationale:* Gives the player information that the game has ended.  
* *Dependencies:* UIR1, GPR6

## Level Requirements
Level functions, design, etc  
*ID:LR1*
### Level start
* *Description:* Starts the player character at a certain point.  
* *Rationale:* Allows the player character to spawn or respawn during gameplay.  
* *Dependencies:* None

*ID:LR2*
### Level 
In early development, we must get a working base of the game.  
A working camera to follow the player actor
The player actor must exist in a 2d plane
The player actor must only be allowed in move within that 2d plane.  Movement restricted to the X and Y axis’ in perspective of the camera.
Controls for the player actor
↑ for up
In game, will aim up
In menus, will move the cursor up one entity
↓ for down
In game, will cause the character to crouch
In menus, will move the cursor down one entity
← for left
In game, will move the player actor left
In menus, will move the cursor left one entity
→ for right
In game, will move the player actor right
In menus, will move the cursor right one entity
Z for shoot
In game, will fire a projectile in the direction the player actor is facing
In menus, will “Accept” or advance the menu one stage
Spacebar for jump
In game, will cause the player actor to jump
In menus, no use
Escape for back/cancel
In game, will bring up menu/pause screen
In menus, will “Cancel” or back out of menus



Intermediate Development:

	After the beginning stage is completed, we can then split work among the team to work on various parts of the game.

Areas of work include:
Enemies:
Basic enemy actors
Spawn and Defeat mechanics.  Will spawn off of the visible screen and move in towards the player actor.  No real AI or behaviour needed.
If an enemy actor comes in contact with the player actor, the player actor dies.
The next stage of enemy would involve them shooting projectiles towards the player actor.
Long-term goal would be for enemies to exhibit behaviour, having a strategy or method of attack that would challenge players.
Stages:
Demo stage:
Would only have a spawn, a small bounded space, and a goal space to trigger a victory condition.
Simple stage:
A bigger playspace, with possible simple platforming obstacles.
Full stage:
A large playspace, with hazards, pitfalls, and more advanced platforming obstacles.
Player advancement:
Game over state
Would trigger when the player runs out of lives.
Projectile firing
Will fire a projectile that can interact with enemy actors and other possible gameplay mechanics.
Power ups
Power ups to enhance the player
Extra Lives
Shield to grant a bonus hit of damage taken before death
Enhanced Projectile properties


Enhanced Player actor properties
Jump Height
Movement Speed

Advanced Development:

	When we have a full game more or less working, these are the areas we can further develop our project.

Mobile app development:
Basic
App will simply generate a code that corresponds with the date.
When entered into game, will provide a power-up of some sort.
Advanced
App will read GPS data on students phone, to check whether they were in school grounds during the day.  If so, they will be able to enter in the code
Future Goal
Port game into mobile devices
Stage Design:
Create alternate styles of level.
Vertically scrolling levels instead of horizontal
“Escape” style games where players are on a timer to finish the stage, could include stage transitions that change depending on stage timers
Puzzle elements that will stop the player until they solve the puzzle.
Two-player co-operative gameplay
Allow a second player character to play locally.
Will have to expand input options for two players
Controller support
Allow modern controller support
Unreal Engine supports modern controllers out of gate, but it’s up to us to make sure the game uses it.
Will also allow greater functionality for two-player co-op gameplay.
Enemies
End stage bosses
End stage bosses with unique behaviour
