# Snake: Part One — Drawing the Grid and Moving a Square

I'm expecting you to have already followed the [Getting Started Tutorial](https://github.com/MrSkroob/Itchy-Tutorials/wiki/Getting-Started). If you've made the apple-catching game too, some of this should look familiar!

Download the [Snake template](https://github.com/MrSkroob/Itchy-Tutorials/blob/main/Snake/Template.zip), extract it, and open the extracted folder in VS Code.

# What we're doing

We're going to build Snake over several tutorials. Today, we'll draw the grid and add a green square that you can move around with WASD.

The [finished project's source code](https://github.com/MrSkroob/Itchy-Tutorials/tree/main/Snake/Source) has quite a bit more going on. We'll start with its drawing functions and build a simpler movement system for this first part.

# What we'll learn

Drawing with the pen, nested loops, grid coordinates, and getting different sprites to work together through messages.

# Renderer.itch

Open `Renderer/Renderer.itch`. This sprite will draw everything.

In the apple-catching game, each apple was a clone. This time, we'll use the pen to draw squares directly onto the stage. While this isn't a factor for our case, drawing things with pen is more performant than clones.

> Moving the sprite moves the pen. Its costume doesn't need to be visible for it to draw.

## Defining our variables

Insert this at the top of the file:

```text
shared number SQUARE_SIZE;
shared number MAX_X;
shared number MAX_Y;

number grid_start_x;
number grid_start_y;
number grid_x;
number grid_y;

number previous_x;
number previous_y;

string GREEN;
string GREY;
```

`SQUARE_SIZE` determines how big each square is. `MAX_X` and `MAX_Y` will give us limits for moving the player around.

We've declared these three variables as `shared` because another sprite will need to read them. The remaining variables are only needed by the renderer.

`previous_x` and `previous_y` will come in handy when we start moving. Leave them alone for now.

## Drawing one square

Before we draw a whole grid, let's work out how to draw one square.

Add this below your variable definitions:

```text
define warp draw_square(x: number, y: number, colour: string) {
    motion_gotoxy(x, y);
    motion_changexby(SQUARE_SIZE / 2);
    motion_changeyby(SQUARE_SIZE / 2);

    pen_setPenColorToColor(colour);
    pen_penUp();
    pen_setPenSizeTo(SQUARE_SIZE / 2);
    pen_penDown();

    motion_changexby(SQUARE_SIZE / 2);
    motion_changeyby(-SQUARE_SIZE / 2);
    motion_changexby(-SQUARE_SIZE / 2);
    motion_changeyby(SQUARE_SIZE / 2);

    pen_penUp();
}
```

We're moving the pen around a small square. Because the pen itself is thick, this fills in the middle too.

Notice the three parameters: `x`, `y`, and `colour`. These let us reuse the same function to draw squares in different places and colours.

> What's `warp`? It runs the procedure without the usual screen refreshes between its blocks. We want the square to appear all at once, rather than watching the pen slowly travel around it. (That said, I'm fairly certain omitting `warp` here is okay.)

We lift the pen at the end so that moving to the next square won't draw a line between them.

## Drawing the grid

We could call `draw_square` hundreds of times by hand, but I don't particularly want to type all that. Let's use loops.

Add this below `draw_square`:

```text
define warp draw_grid(
    x: number,
    y: number,
    squares_left: number,
    squares_up: number
) {
    grid_start_x = x - (squares_left * SQUARE_SIZE);
    grid_start_y = y + (squares_up * SQUARE_SIZE) - (SQUARE_SIZE / 2);

    MAX_X = squares_left - 1;
    MAX_Y = squares_up - 1;

    for i = 0, squares_up * 2, 1 {
        grid_y = grid_start_y - (i * SQUARE_SIZE);

        for j = 0, squares_left * 2, 1 {
            grid_x = grid_start_x + (j * SQUARE_SIZE);
            draw_square(grid_x, grid_y, GREY);
        }
    }
}
```
> Here is where `warp` would be mandatory. Scratch waits for a bit for each repeat block (about 1/30th of a second). 

There are two loops here. The outer loop picks a row, and the inner loop draws the squares across that row. Once the row is finished, we move down and do it again.

This is called a **nested loop**: a loop inside another loop.

For example:

```text
for j = 0, 22, 1 {
    // Do something here.
}
```

starts `j` at 0, increases it by 1 each time, and stops before 22. That's 22 repetitions: 0 through 21.

Multiplying `j` by `SQUARE_SIZE` spaces the squares out evenly. If each square is 20 units wide, each new column starts 20 units further across.

## Starting the renderer

Add this below your functions:

```text
event event_whenflagclicked() {
    looks_hide();
    pen_penUp();
    pen_clear();

    SQUARE_SIZE = 20;
    GREEN = "#11D18C";
    GREY = "#525252";

    draw_grid(0, 0, 11, 8);
}
```
> Actually, try compiling now. You'll see that variables now have literal colours inside of them. This is a hack that's only possible with Itchy (though you can also modify the scratch files yourself...). 

`pen_clear()` removes the previous drawing, so clicking the green flag gives us a fresh board.

Our call to `draw_grid` draws 22 columns and 16 rows of grey squares. The colour strings are hex colour codes; change them if you want a different look.

> The squares sit next to each other, so the board can look like one grey area. We still have a grid: we're going to move in steps of one square.

# Snake.itch

Open `Snake/Snake.itch`. This file will handle the player's position and keyboard controls.

## Grid coordinates

Declare these variables at the top:

```text
shared number head_x;
shared number head_y;

number move_delay;
```

We're calling the position `head_x` and `head_y` because this square will eventually become the snake's head.

These are **grid coordinates**. Increasing `head_x` by 1 means moving one whole square to the right.

If `SQUARE_SIZE` is 20, moving from `head_x = 0` to `head_x = 1` moves the drawing 20 Scratch units. That will keep the player lined up with the board.

`move_delay` controls how long we wait between movement steps.

# Back to Renderer.itch

We know where the player is. Now we need to draw it.

## Drawing the player

Add this function below `draw_grid`:

```text
define warp render() {
    draw_square(
        previous_x * SQUARE_SIZE,
        previous_y * SQUARE_SIZE - (SQUARE_SIZE / 2),
        GREY
    );

    draw_square(
        head_x * SQUARE_SIZE,
        head_y * SQUARE_SIZE - (SQUARE_SIZE / 2),
        GREEN
    );

    previous_x = head_x;
    previous_y = head_y;
}
```

There are two calls to `draw_square` here. First, we paint the previous position grey. Then, we paint the current position green.

Why bother painting the previous position? Pen drawings stay where you leave them. If we only drew the green square, we'd leave a green trail everywhere we went.

> That might sound useful for Snake, but eventually we need control over exactly which squares belong to the body. An endless trail would get out of hand pretty quickly.

> An older version of this project had you looping over a list and drawing parts of its body. This was swapped out for (negligible) performance reasons. 

Multiplying the grid position by `SQUARE_SIZE` converts it into grid coordinates. The extra subtraction from the y coordinate matches the offset used when drawing the grid, so our green square covers a grey square exactly.

Finally, we remember the current position so we can paint over it next time.

## Listening for a message

Add this event below your existing green-flag event:

```text
event event_whenbroadcastreceived(@message("render")) {
    render();
}
```

Now another sprite can broadcast `"render"` whenever it wants the picture updated. We could also use a `forever` block to constantly render, but we only want to draw when things have changed. 

## Starting in the right order

Replace the renderer's existing green-flag event with this version:

```text
event event_whenflagclicked() {
    looks_hide();
    pen_penUp();
    pen_clear();

    SQUARE_SIZE = 20;
    GREEN = "#11D18C";
    GREY = "#525252";

    previous_x = 0;
    previous_y = 0;

    draw_grid(0, 0, 11, 8);
    event_broadcast(@message("start"));
}
```

We draw the grid **before** broadcasting `"start"`. Otherwise, the player could be drawn first and then get painted over by the grid. A grey square on a grey board is a bit difficult to play with.

# Back to Snake.itch

## Adding controls

Add this below your variable definitions:

```text
event event_whenbroadcastreceived(@message("start")) {
    looks_hide();

    head_x = 0;
    head_y = 0;
    move_delay = 0.15;

    event_broadcastandwait(@message("render"));

    forever {
        if sensing_keypressed("a") and head_x > -MAX_X {
            head_x -= 1;
        } elseif sensing_keypressed("d") and head_x < MAX_X {
            head_x += 1;
        } elseif sensing_keypressed("w") and head_y < MAX_Y {
            head_y += 1;
        } elseif sensing_keypressed("s") and head_y > -MAX_Y {
            head_y -= 1;
        }

        event_broadcastandwait(@message("render"));
        control_wait(move_delay);
    }
}
```

The first `"render"` message draws the player at its starting position. After that, we repeatedly check the keyboard, update the position, and ask the renderer to draw it again.

We've used `elseif` so only one movement happens per step, even if you hold two keys. This keeps the square moving along the grid rather than diagonally across it.

The comparisons with `MAX_X` and `MAX_Y` keep the square within our movement limits. For example, we only increase `head_x` if it's still less than `MAX_X`.

# Try it out

Save your files, compile the whole project, and open the new project in Scratch. Then:

1. Click the green flag. You should see the grey board and one green square.
2. Hold A, D, W, or S. The square should move one grid space at a time.
3. Release the keys. The square should stop.
4. Check that its previous position turns grey again.
5. Move towards each edge. The square should stop at the movement limits.
6. Click the green flag again. The board should reset and the square should return to its starting position.

You can leave `Stage.itch`, `Apple.itch`, and `Snake Head.itch` empty for this part. All the drawing comes from `Renderer.itch`, and all the controls come from `Snake.itch`.

Next time, we'll give our square a direction and have it keep moving, ready to turn it into a snake.
