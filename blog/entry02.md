# Entry 2
##### 12/19/26

### Content 

I have been learning **Phaser** by following tutorials like [Phaser 3 Official Tutorials & Docs](https://phaser.io) and practicing how to step up a basic 2D game. So far , I've learned how to load image in `preload()` , add sprites to the screen in `create()` , and move a player around using keyboard arrow keys in `update()` . An example of what I practiced is this:

```javascript
function update() {
if (this.cursors.left.isDown) {
  this.player.setVelocityX(-160); 
  } else if (this.cursors.right.isDown) {
  this.player.setVelocityX(160);
  } else { 
          this.player.setVelocityX(0);
        }
    }
    ```
  
A problem I had was getting my player sprite to appear on screen because of a broken file path, and I fixed it by checking my folder names and reloading the live server.

### EDP 

I am currently in the researching stage still because I still haven't gotten code like this and more advanced yet because my project is about tic tac toe remix and I would still need to do more work and researching. 

[previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
