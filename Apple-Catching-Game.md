# Getting the files
I'm expecting you to have already read the [Getting Started Tutorial](https://github.com/MrSkroob/Itchy-Tutorials/wiki/Getting-Started). You can get the files for this tutorial here: https://github.com/MrSkroob/Itchy-Tutorials/blob/main/Apple-Catching-Game/Template.zip

# What you'll be making
You'll be making a simple apple catching game. It may seem straightforward to you, but the point of this is to get you familiar with the tools and language. 

## Stage.itch
Open up stage.itch; we'll be defining some variables here. It's always a good habit to define some constants you know you'll use beforehand in any language. This way, instead of needing to remember "the largest X coordinate is 240 in Scratch", you just need to remember the variable "MAX_X". 

```
shared number MAX_Y;
shared number MAX_X;
shared number MIN_X;
shared number MIN_Y;

shared number score; 
shared number lives;
shared bool gameRunning;
```

Then, we will assign some initial values to these variables. We want to start the game *after* we assign them. What if we check if `lives == 0` before we assign them? We instantly lose! That's not great. 
```
event event_whenflagclicked() {
    gameRunning = true;
    score = 0;
    lives = 3;
    MAX_Y = 180;
    MIN_Y = -180;
    MAX_X = 240;
    MIN_X = -240;
    event_broadcast(@message("start"));
}
```
`@message("start")` is nothing special. If you want, you could replace it with just `"start"`. This is only useful for the LSP/other tools to know what to suggest. 

## Apple.itch
### Main loop
This sprite will be the most complex sprite of our project.

We'll make use of our message from before.
```
event event_whenbroadcastreceived(@message("start")) {
    looks_hide();
    while gameRunning {
        control_wait(operator_random(1, 10) / 10);
        control_create_clone_of("_myself_");
    }
}
```
> Maybe you can modify this to increase the difficulty over time by making apples fall faster and faster?

### Falling apple
Stay in `apple.itch`. Insert this code beneath:
```
event control_start_as_clone() {
    motion_sety(MAX_Y);
    motion_setx(operator_random(MAX_X, MIN_X));
    looks_show();

    while (not sensing_touchingobject(@sprite("Basket"))) and motion_yposition() > (MIN_Y + 20) {
        motion_changeyby(-5);
    } 

    if sensing_touchingobject(@sprite("Basket")) {
        score += 1;
    } else {
        lives -= 1;
        if lives == 0 {
            event_broadcast(@message("game over"));
        }
    }

    control_delete_this_clone();
}
```
We're basically moving the apple down until either:
1. We touch the basket
2. We reach the bottom of the screen.

Then, we check if we touched the basket. If we did:
1. Increase the score
2. Decrease the lives

and finally, if we lost all our lives, end the game.

## Basket.itch
Now we finally code the player! You're nearly done. 

We define our variable...
```
number speed;
```
> Maybe increase/decrease our speed in relation to difficulty?

### Movement
Then add controls...
You can change "a" to "left arrow" and "d" to "right arrow" if you prefer using those instead.
```
event event_whenbroadcastreceived(@message("start")) {
    motion_gotoxy(0, MIN_Y + 50);
    speed = 10;
    forever {
        if sensing_keypressed("a") {
            motion_changexby(-speed);
        }
        if sensing_keypressed("d") {
            motion_changexby(speed);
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
