## **AS91906 and AS91907**
# **Plan**


## **Description**

You are trying to colonise planet Jamiro, but the alien race Jamirons have a solid defense and won't let you in easily. When you start the game, you enter your name, the other player's name, and amount of lives for both of you. After pressing start, you and the other player will be able to control the 2 main aliens whose goal is to dodge and shoot as many aliens as they can. Try to score the most points so you can get on the highscore board before you die. 

As player1, you use the mouse to move your alien and the left click button to shoot. Player2 will use the WASD keys on the keyboard to move and space key to shoot. 

[comment]: <> (Add this description to the read me file)

**Layout**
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

**Inputs/Outputs**

**Processing**

**Variables**

**Global**

frmPlanetJamiro.cs

int
* score1
* score2
* lives1
* lives2
* enemySpeed = random
* bulletSpeed = random
* bulletSpeed2 = random

bool
* left
* right
* up
* down

string
* move

Alien1.cs

**Local**

private int
* x
* y
* width
* height

private Image
* alien1

private Rectangle
* alien1Rec

Alien2.cs

**Local**
* x
* y
* width
* height

private Image
* alien2

private Rectangle
* alien2Rec

Enemy.cs
**Local**


**Pseudocode**

