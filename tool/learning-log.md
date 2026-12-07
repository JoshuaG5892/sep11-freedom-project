# Tool Learning Log

## Tool: **Phaser**

## Project: **Trying to do an animation**

---

### 10/22/26:
* preload() means like load assets which means it loads my characters,images, and sound.
* create() is like a setup it runs once right after loading finishes. It places everything on the screen
* update() (is the game loop) It runs constantly (60 times every second) it also checks what keys your pressing

### 11/06/26:
* I learned this.load.spritesheet() in preload() and set the exact framewidth and frameheight for characters
* I used this.anims.create() inside create() to define the animation key.
* How to use movement sprite.anims.play(key,true) inside updates() when arrow keys are pressed 

### 11/28/26
* I learned this.input.keyboard.createCursorKeys() to set up the arrows keys in create()
* I used sprite.setVelocityX() and sprite.setVelpcityY() inside update() To make my character actually move across the screen when the key is pressed
* Add platforms or objects for my character to collide with using this.physics.add.collider()

  ### 12/7/26
  * Added gravity and bounce using sprite.setGravityY() and spirte.setBounce()
  * Used this.physics.add.overlap() to collect items
  * Created a score variable and used this.add.text() in create() to show players points
<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
