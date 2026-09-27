I'm assuming you've already finished the first tutorial! Now we're going to modify it so it's more fun.

If you're following along from https://github.com/MrSkroob/Itchy-Tutorials/wiki/Apple-Catching-Game, then skip right to `lists and difficulties` and modify your own project from there.

If you want to start fresh, find the template zip file here: https://github.com/MrSkroob/Itchy-Tutorials/blob/main/Apple-Catching-Game-Upgrade/Template.zip. Again, I'm expecting you to have already followed the [Getting Started Tutorial](https://github.com/MrSkroob/Itchy-Tutorials/wiki/Getting-Started).

# What we're doing
Our goal today is to add levels to our game. The higher the level you are, the more difficult the game will be. We'll also be adding some power ups. 

# What we'll learn
Lists, function definitions and typing.

# Stage.itch
We're going to be defining the difficulty and requirements for each level.

If you've programmed in C, java, etc., you may think I should've written `arrays`, but that's not quite right. Arrays do not change size during runtime (i.e. it does not get bigger or shrink while your project runs). 

Navigate into `stage.itch` and insert this:
```
shared number level;

shared list levels;
shared list levelsAppleFrequency;
```
into your variable definitions. 

`level` will determine the current level you're on.
`levels` will determine the score you need for each level.
`levelsAppleFrequency` will determine how frequently apples drop per level (higher = more apples). 

Now, we will design each level.

For each level we need to write:
```
// level 1
data_addtolist(3, levels);
data_addtolist(1, levelsAppleFrequency);
```
This basically means "score 3 points before increasing to the next level". 1 is our frequency. 
> Note that 1 is not apples/second. You could probably figure out what the frequency is from reading the code in `Apple.itch`

The issue is, doing this for every single difficulty is going to get tiring real quick. We can make it less tedious (and more readable) by defining a procedure. 
> A procedure is similar to a function but does not return anything. We will talk about returns later.

Our procedure will look like this:
```
define addLevel(threshold: number, appleFrequency: number) {
    data_addtolist(threshold, levels);
    data_addtolist(appleFrequency, levelsAppleFrequency);
}
```

Plop that function wherever you want (as long as it's below the variable definitions). 

Now, we can just do:


```
addLevel(3, 1);
addLevel(6, 2);
addLevel(12, 3);
```

Do this for as many levels as you want.

# Apple.itch
Now, let's actually make the game harder as you level up.

We're defining another function:

```
define getFrequency(level: number) {
    if level > data_lengthoflist(levels) {
        return levelsAppleFrequency[data_lengthoflist(levels)];
    }
    return levelsAppleFrequency[level];
}
```
> What's a `return`? Think of it like you handing a number called `level` to a person, and they will hand you something back i.e. `return`ing.

Notice that if you hover over `getFrequency`, you'll see it returns `var` (assuming you're using the VS Code extension).

<img width="503" height="151" alt="image" src="https://github.com/user-attachments/assets/c1b3b0a7-3ba6-4572-ba3f-71856ff8b9a6" />

> Yes, this is light theme. No, I don't usually code with this. I'm using light theme here specifically so the printer doesn't use the GDP of a small country.

While this will work, we *know* that there will only ever be a `number` being returned from this function. So we can annotate it like this:
```
define getFrequency(level: number) -> number {
    if level > data_lengthoflist(levels) {
        return levelsAppleFrequency[data_lengthoflist(levels)];
    }
    return levelsAppleFrequency[level];
}
```
> Why would we ever do this? Mostly for readability. What if you came back to a super complex project a few weeks later? It's very helpful to have: `functionThatLooksLikeShouldReturnANumberButActuallyReturnsAString -> string` <br />
rather than <br />
`functionThatLooksLikeShouldReturnANumberButActuallyReturnsAString`.

Now, let's use it.

Find where you create the clones of the apple and replace it with this:

```
event event_whenbroadcastreceived(@message("start")) {
    looks_hide();

    while gameRunning {
        control_wait(operator_random(1, 10) / getFrequency(level));
        control_create_clone_of("_myself_");
    }
}
```