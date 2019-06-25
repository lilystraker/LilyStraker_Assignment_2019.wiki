## **AS91906 and AS91907**
# **Plan**


## **Description**

You are trying to colonise planet Jamiro, but the alien race Jamirons have a solid defense and won't let you in easily. When you start the game, you enter your name, the other player's name, and amount of lives for both of you. After pressing start, you and the other player will be able to control the 2 main aliens whose goal is to dodge and shoot as many aliens as they can. Try to score the most points so you can get on the highscore board before you die. 

As player1, you use the mouse to move your alien and the left click button to shoot. Player2 will use the WASD keys on the keyboard to move and space key to shoot. 

[comment]: <> (Add this description to the read me file)

## **Layout**
![Imgur](https://i.imgur.com/D8XWJL2.png)

1. label
1. label
1. label
1. txtName1
1. lblScore1
1. txtLives1
1. lblTitle
1. label
1. label
1. label
1. txtName2
1. lblScore2
1. txtName2
1. object
1. bullet1
1. player1
1. bullet2
1. player2
1. label
1. label
1. lblAmmo1
1. lblCharged1
1. label
1. label
1. lblAmmo2
1. lblCharged2
1. tmrPlayer1
1. tmrPlayer2
1. tmrObstacle
1. tmrBullet1
1. tmrBulletUse1
1. tmrBulletRecharge1
1. tmrBullet2
1. tmrBulletUse2
1. tmrBulletRecharge2

## **Inputs/Outputs**

## **Processing**

## **Variables**

**Global**

**frmPlanetJamiro.cs**

_int_  
* score1
* score2
* lives1
* lives2
* enemySpeed = random
* bulletSpeed = random
* bulletSpeed2 = random

_bool_
* left
* right
* up
* down

_string_
* move  

**Alien1.cs**  
**Local**  
_private int_
* x
* y
* width
* height

_private Image_
* alien1

_private Rectangle_
* alien1Rec  

**Alien2.cs**  
**Local**  
_private int_
* x
* y
* width
* height

_private Image_
* alien2

_private Rectangle_
* alien2Rec  

**Enemy.cs**
 
**Local**  
_private int_
* x 
* y = spacing
* width
* height

_private Image_
* enemy

_private Rectangle_
* enemyRec

_private int_
* score1
* score2



**Bullet2.cs**  
**Local**  
_private int_
* x = alien2Rec.X
* y = alien2Rec.Y + 15
* width
* height

_private image_
* bullet2

_private Rectangle_
* bullet2Rec

## **Pseudocode**  
PROGRAM PlanetJamiro
