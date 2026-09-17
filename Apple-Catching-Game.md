# Getting the files
I'm expecting you to have already read the [Getting Started Tutorial](https://github.com/MrSkroob/Itchy-Tutorials/wiki/Getting-Started). You can get the files for this tutorial here: https://github.com/MrSkroob/Itchy-Tutorials/blob/main/Balloon-Catching-Game/Template.zip

# What you'll be making
You'll be making a simple apple catching game. It may seem straightforward to you, but the point of this is to get you familiar with the tools and language. 

## Stage.itch
Open up stage.itch; we'll be defining some variables here. It's always a good habit to define some constants you know you'll use beforehand in any language. This way, instead of needing to remember "the largest X coordinate is 240 in Scratch", you just need to remember the variable "MAX_X". 

```
shared number MAX_Y; // you can tell that this is storing the maximum Y coordinate
shared number MAX_X; // you can tell that this is storing the maximum X coordinate
shared number MIN_X; // etc...
shared number MIN_Y;

shared number score; 
shared number lives;
shared bool gameRunning;
```

Then, we will assign some initial values to these variables. We want to start the game *after* we assign them. What if we check if `lives == 0` before we assign them? We instantly lose! That's not great. 
```
event event_whenflagclicked() { // recognise this? This is the green flag block!
    gameRunning = true;
    score = 0;
    lives = 3;
    MAX_Y = 180;
    MIN_Y = -180;
    MAX_X = 240;
    MIN_X = -240;
    event_broadcast(@message("start")); // this is our broadcast block!
    /*
    Note that:
    event_broadcast("start")
    also works. Though if you want type suggestions, I recommend using @message().
    */
}
```
## Apple.itch
### Main loop
This sprite will be the most complex sprite of our project.

We'll make use of our message from before.
```
event event_whenbroadcastreceived(@message("start")) {
    looks_hide(); // the hide block!

    while gameRunning { // we will keep spawning apples while the game runs
        control_wait(operator_random(1, 10) / 10); // perhaps you can use a variable called 'difficulty' to make apples spawn more frequently?
        control_create_clone_of("_myself_"); // spawns an apple
    }
}
```

### Falling apple
Stay in `apple.itch`. Insert this code beneath:
```
event control_start_as_clone() {
    /*
    Before showing up, we want to move the apple to the correct position.
    It's a good habit to do this. In practice, for this code, it makes no difference if the
    hide block is above or below. 
    */
    motion_sety(MAX_Y); // start at the top of the screen
    motion_setx(operator_random(MAX_X, MIN_X)); //... and go to a random x position
    looks_show(); // finally, show the sprite in the correct position.

    /* we want to keep moving the sprite downwards UNTIL:
    1. we touch the basket
    2. our y position is close to the ground
    */
    while (not sensing_touchingobject(@sprite("Basket"))) and motion_yposition() > (MIN_Y + 20) {
        motion_changeyby(-5);
    } 

    // if we were touching the basket, we gain points!
    // perhaps there's a way to have different costumes have different points? 
    // Perhaps: looks_costumenumbername("name") == "rainbow apple"?
    if sensing_touchingobject(@sprite("Basket")) {
        score += 1;
    } else {
        // the only other possible situation other than touching the basket is if we hit the bottom. 
        lives -= 1;
        if lives == 0 {
            event_broadcast(@message("game over"));
        }
    }

    // don't forget to clean up the clone so we don't use up resources!
    control_delete_this_clone();
}
```

## Basket.itch
Now we finally code the player! You're nearly done. 

We define our variable...
```
// perhaps we can change this for difficulty? Faster = easier, slower = harder.
number speed;
```
### Movement
Then add controls...
You can change "a" to "left arrow" and "d" to "right arrow" if you prefer using those instead.
```
event event_whenbroadcastreceived(@message("start")) {
    motion_gotoxy(0, MIN_Y + 50); // start position. centre of the screen and slightly above the bottom.
    speed = 10;
    forever {
        if sensing_keypressed("a") {
            motion_changexby(-speed); // move left
        }
        if sensing_keypressed("d") {
            motion_changexby(speed); // move right
        }
    }
}
```
### Game over
To keep it simple, we'll just use the `looks_say` block to tell the user the score. Insert this under the movement code you've already written:
```
event event_whenbroadcastreceived(@message("game over")) {
    looks_say(operator_join(operator_join("Game over!", " Your score is: "), score));
    control_stop("other scripts in sprite");
    gameRunning = false;
}
```
