# App05: RT Space Shooter

## Description

The objective of this game is to survive waves of enemies by shooting at them, similarly to a typical retro style space shooter game, but each power up gained will also be gained by certain enemies. Power ups are also saved so players must select which power ups they wish to take and which would make the enemies too difficult

## Features

1. Player can move left, right, up and down using the w,a,s,d keys or the arrow keys
2. Players can shoot projectiles using either the space key or by clicking their mouse
3. There will be 5 rounds 
4. Enemies will spawn in waves and each round can have multiple waves
5. Enemies can come into contact with projectiles, causing them to disappear and the player will gain points
6. Enemies can come into contact with the player, causing them to disappear and the player to lose a life
7. Enemies can leave the screen, causing them to disappear
8. Player will have 3 lives, and if all are gone, the game will be ended
9. Asteroids will spawn which, when shot, drop power ups
10. Players can collect power ups to change their projectiles
11. Multiple power ups can be held on the player
12. Certain enemies may spawn which shoot projectiles
13. These enemies will have the same power ups as the players
14. Once all enemies have disappeared, the next round will start
15. The fifth round will contain a boss
16. The boss will have a greater hit box and also have all power ups that the player has
17. Beating the boss will beat the game

## ScreenShot

Player and Enemies 

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/734c123a-1230-43f7-98dd-41d5bb88583e)


Shooting from player

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/434cae04-7228-4ab7-b496-ed80ce35cf27)

Shooting with power up (Vertical)

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/be98948b-1abe-4fd0-af6d-b99a55db86df)

Asteroids and shooting enemies

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/b72cc4e0-0566-43d2-9e29-b7b521d7edea)


Enemies shooting

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/80ecc693-68e7-480f-aed6-624232d42b3a)

Player with multiple powers

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/dedf244a-57af-4328-9454-1efb410291ca)


Enemies with same power ups as player

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/20486d32-d55f-4f26-b590-4109e7b7b908)


Lose game

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/aa6b5dfc-20eb-4daa-9e55-7abead73538a)

Win screen

![image](https://github.com/apinayanxyz/SpaceTestrepos/assets/103939256/ceff8373-af7f-43b7-8832-bd111482c6ce)

## Testing

Player movement

| Test No | Proposed Test                      | Data Entered | Expected Result    | Actual Result      | Comments  |
|:-------:|------------------------------------|--------------|--------------------|--------------------|-----------|
| 01      | Player movement when in bounds     | W            | Moves up           | Moves up           | Expected  |
| 02      | Player movement when in bounds     | A            | Moves right        | Moves left         | Expected  |
| 03      | Player movement when in bounds     | S            | Moves down         | Moves down         | Expected  |
| 04      | Player movement when in bounds     | D            | Moves right        | Moves right        | Expected  |
| 05      | Player movement when not in bounds | W            | Doesnt move player | Doesnt move player | Expected  |
| 06      | Player movement when not in bounds | A            | Doesnt move player | Doesnt move player | Expected  |
| 07      | Player movement when not in bounds | S            | Doesnt move player | Doesnt move player | Expected  |
| 08      | Player movement when not in bounds | D            | Doesnt move player | Doesnt move player | Expected  |

Projectiles

| Test No | Proposed Test                | Data Entered | Expected Result               | Actual Result                 | Comments  |
|:-------:|------------------------------|--------------|-------------------------------|-------------------------------|-----------|
| 01      | Input when cooldown off      | Space        | Fires                         | Fires                         | Expected  |
| 02      | Input when cooldown on       | Space        | Doesn't fire                  | Doesn't fire                  | Expected  |
| 03      | Projectile hits enemy        | null         | Both disappear                | Both disappear                | Expected  |
| 04      | Double power up obtained     | Space        | Fires 2 next to eachother     | Fires 2 next to eachother     | Expected  |
| 05      | Triple power up obtained     | Space        | Fires 3 next to eachother     | Fires 3 next to eachother     | Expected  |
| 06      | Both 04 and 05               | Space        | Fires 5                       | Fires 5                       | Expected  |
| 07      | Vertical obtained            | Space        | Shoots 2 that move diagonally | Shoots 2 that move diagonally | Expected  |
| 08      | Enemy Projectile hits player | null         | Player loses life             | Player loses life             | Expected  |

Power ups

| Test No | Proposed Test      | Data Entered       | Expected Result                               | Actual Result                                 | Comments |
|:-------:|--------------------|--------------------|-----------------------------------------------|-----------------------------------------------|----------|
| 01      | Power up creation  | Asteroid destroyed | Random power up created at asteroid location  | Random power up created at asteroid location  | Expected |
| 02      | Power op collected | Collision          | Power up disappears                           | Power up disappears                           | Expected |
| 03      | Type obtained      | Double             | Double boolean becomes true                   | Double boolean becomes true                   | Expected |
| 04      | Type obtained      | Triple             | Triple boolean becomes true                   | Triple boolean becomes true                   | Expected |
| 05      | Type obtained      | Vertical           | Vertical boolean becomes true                 | Vertical boolean becomes true                 | Expected |
| 06      | Type obtained      | Cooldown reduced   | Cooldown halved                               | Cooldown halved                               | Expected |
| 07      | Type obtained      | Projectile speed   | Speed doubled                                 | Speed doubled                                 | Expected |

Misc

| Test No | Proposed Test      | Data Entered               | Expected Result       | Actual Result         | Comments |
|:-------:|--------------------|----------------------------|-----------------------|-----------------------|----------|
| 01      | Player health is 0 | Health                     | Game ends             | Game ends             | Expected |
| 02      | Player collision   | Shooting enemy             | Player loses life     | Player loses life     | Expected |
| 03      | Player collision   | Basic enemy                | Player loses life     | Player loses life     | Expected |
| 04      | Player collision   | Projectile                 | Player loses life     | Player loses life     | Expected |
| 05      | Player collision   | Power up                   | Player gains power up | Player gains power up | Expected |
| 06      | Create wave        | Destroyed enemies != total | Doesnt call method    | Doesnt call method    | Expected |
| 07      | Create wave        | Destroyed enemies = total  | Creates wave          | Creates wave          | Expected |
| 08      | Asteroid creation  | Cooldown on                | Doesnt call method    | Doesnt call method    | Expected |
| 09      | Asteroid creation  | Cooldown off               | Creates asteroid      | Creates asteroid      | Expected |

## Presentation

Presentation of work :
 https://youtu.be/znGh29HSYwk

* Bugs from presentation fixed
* Bugs caused from asteroid creation class not being called and removal of enemies not working 

## Evaluation

### Improvements and new features
1. Add sounds
2. Use unity
3. Add score system
4. Boss
5. More varied power-ups
