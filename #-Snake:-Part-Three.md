We've got a snake. Let's finally give it something to eat.

Welcome back! Hopefully you've already finished [Part Two](https://github.com/MrSkroob/Itchy-Tutorials/wiki/Snake-‐-Part-2), otherwise none of this would make sense. 
# What we're doing

We'll spawn a red apple on an empty grid square. When the snake's head reaches it, the snake will become one square longer and another apple will appear.

We'll keep drawing the green head and following it with a grey square to erase the old tail. The body stays on the board between them.

# What we'll learn

Checking coordinate pairs, choosing a valid random position, and inserting items into a circular queue while keeping its pointers in the right places.

# Apple.itch

Open `Apple/Apple.itch`. This sprite will choose where the apple goes. The renderer will draw it.

## Defining our variables

Insert these at the top:

```text
shared list apple_location;

number try_x;
number try_y;
number x_pointer;
number y_pointer;

bool spawning;
```

`apple_location` will contain two items: the apple's x coordinate and its y coordinate. They're grid coordinates, just like `head_x` and `head_y`.

`try_x` and `try_y` hold a position we're considering. We only put it into `apple_location` once we've checked that the snake isn't there.

## Finding a coordinate pair

Add this below the variable definitions:

```text
define warp normalise_pointer(pointer: number) {
    x_pointer = pointer * 2;
    y_pointer = x_pointer + 1;
    x_pointer += 1;
    y_pointer += 1;
}
```

This is the same helper as in `Snake.itch`. Each sprite has its own procedures, so we need it here too.

Remember: queue slot 0 uses list items 1 and 2. Slot 1 uses items 3 and 4, and so on.

## Choosing an empty square

Add this function next:

```text
define spawn(x: number, y: number) {
    apple_location[1] = "";
    apple_location[2] = "";

    if not snake_length < (MAX_X * 2 + 1) * (MAX_Y * 2 + 1) {
        return;
    }

    try_x = x;
    try_y = y;
    spawning = true;

    while spawning {
        spawning = false;

        for i = 0, snake_length + 1, 1 {
            if i != tail_pointer {
                normalise_pointer(i);

                if (snake_part_locations[x_pointer] == try_x
                    and snake_part_locations[y_pointer] == try_y) {
                    spawning = true;
                }
            }
        }

        if spawning {
            try_x = operator_random(-MAX_X, MAX_X);
            try_y = operator_random(-MAX_Y, MAX_Y);
        }
    }

    apple_location[1] = try_x;
    apple_location[2] = try_y;
}
```

We start by clearing the apple's coordinates. An empty string means there isn't an apple to draw yet.

Then, we check our proposed position against the snake. Both coordinates need to match: sharing the snake's x coordinate doesn't matter if the y coordinate is different.

If the position is occupied, we choose another random position and check again. We keep doing this until a complete check finds no overlap.

> Why `snake_length + 1`? That's how many coordinate pairs our queue contains. We skip `tail_pointer` because that slot remembers the expired position to erase; it isn't part of the current body. The current head might be in any of the other slots, including the last one.

The check near the beginning stops spawning once the snake's declared length reaches the board's capacity. With our movement limits, that's 21 columns multiplied by 15 rows. We leave the apple empty instead of searching for a free square on a full board.

## Listening for a spawn message

Add this below the function:

```text
event event_whenbroadcastreceived(@message("spawn")) {
    looks_hide();
    spawn(
        operator_random(-MAX_X, MAX_X),
        operator_random(-MAX_Y, MAX_Y)
    );
}
```

Now we can ask for a new apple by broadcasting `"spawn"`.

The Apple sprite stays hidden. Its job is to choose the coordinates; the pen drawing comes later.

# Snake.itch

Open `Snake/Snake.itch`.

## Sharing the expired slot

Change the existing declaration:

```text
number tail_pointer;
```

to:

```text
shared number tail_pointer;
```

The Apple sprite now needs to read it so it can skip the expired slot when checking the body.

Add these declarations alongside your other variables:

```text
number local_x;
number local_y;
bool ate_apple;
```

`local_x` and `local_y` temporarily remember a pair while we insert more items into the list. `ate_apple` tells us whether this movement step needs a replacement apple.

## Making room for another body square

Keep `normalise_pointer`, `enqueue`, and `update_direction` from Part Two. Add this new function below them:

```text
define warp resize() {
    tail_pointer = operator_mod(head_pointer + 1, snake_length + 1);
    normalise_pointer(tail_pointer);

    local_x = snake_part_locations[x_pointer];
    local_y = snake_part_locations[y_pointer];

    data_insertatlist(local_x, x_pointer, snake_part_locations);
    data_insertatlist(local_y, y_pointer, snake_part_locations);

    if tail_pointer == 0 and head_pointer > -1 {
        head_pointer += 1;
    }

    snake_length += 1;
}
```

We're using the source project's approach: insert a duplicate coordinate pair just after the recorded head in the circular queue.

The duplicated pair is the spare, expired position. On the next enqueue, the new head replaces one copy and the grey square uses the other. That makes the grey square repeat a position it has already erased, while the green head adds a new square. The visible body becomes one square longer.

> We save **both** coordinates before inserting anything. Inserting the x item shifts the following items, so reading the y coordinate afterwards would use the wrong position.

### What happens when the queue wraps?

If the recorded head is in the last slot, the slot after it is slot 0. `operator_mod` handles that wraparound.

Inserting a pair at slot 0 shifts every existing pair one slot to the right. That includes the recorded head, so we increase `head_pointer` by 1 too.

The `head_pointer > -1` check handles our startup value of -1, which means the first movement hasn't been recorded yet.

These two details keep the insertion working wherever the head is in the queue.

## Eating an apple

Add this function below `resize`:

```text
define warp touching() {
    ate_apple = false;

    if apple_location[1] != "" {
        if (head_x == apple_location[1]
            and head_y == apple_location[2]) {

            resize();
            ate_apple = true;
            apple_location[1] = "";
            apple_location[2] = "";
        }
    }
}
```

Only the head eats the apple, so we compare the head's coordinates directly with the apple's coordinates.

If they match, we grow the queue and mark the apple as eaten. Clearing its coordinates prevents it from being treated as another apple while we arrange its replacement.

## Starting everything in order

Replace the snake's existing `"start"` event with this version:

```text
event event_whenbroadcastreceived(@message("start")) {
    looks_hide();

    head_x = 0;
    head_y = 0;
    x_direction = 0;
    y_direction = 0;
    direction_queued = "left";

    tail_x = head_x;
    tail_y = head_y;
    move_delay = 0.3;
    head_pointer = -1;
    tail_pointer = 0;
    snake_length = 5;
    ate_apple = false;

    data_deletealloflist(snake_part_locations);
    for i = 0, snake_length + 1, 1 {
        data_addtolist(0, snake_part_locations);
        data_addtolist(0, snake_part_locations);
    }

    apple_location = ["", ""];
    event_broadcastandwait(@message("spawn"));
    event_broadcast(@message("controls"));
}
```

This follows the startup code currently in Part Two on GitHub: the recorded body positions initially overlap at `(0, 0)`, and the body unfolds as the head moves left.

We create the two apple list items **before** asking the Apple sprite to assign to them. Then we wait for it to choose a position before starting the controls and movement scripts.

> Assigning to `apple_location[1]` replaces an existing item. It doesn't create that item in an empty list. That's why we initialise the list first.

## Updating the movement loop

Keep the keyboard-reading `"controls"` handler from Part Two. Replace the separate movement handler with this:

```text
event event_whenbroadcastreceived(@message("controls")) {
    forever {
        update_direction();

        head_x += x_direction;
        head_y += y_direction;

        touching();
        enqueue();

        if ate_apple {
            event_broadcastandwait(@message("spawn"));
        }

        event_broadcastandwait(@message("render"));
        control_wait(move_delay);
    }
}
```

There should be two handlers for `"controls"`: one reads the keyboard, and this one moves the snake. Both start when we broadcast the message.

> The event header has one pair of parentheses around its argument. Remove the extra `()` if you copied the movement header from Part Two's current wiki snippet.

The order here matters:

1. Move the head to its next grid position.
2. Check for an apple and enlarge the queue if we ate it.
3. Record the head using the queue's updated size.
4. Choose a replacement apple, if needed.
5. Draw the changes.

Growing **before** `enqueue` makes the grey square repeat its previous position on that step, so the visible body gains a square immediately.

Spawning **after** `enqueue` means the new head position is already in the list when the Apple sprite checks it. We use `event_broadcastandwait` so the movement script can't change the queue halfway through that check.

# Renderer.itch

Now we can choose an apple position and eat it. We should probably make it visible.

## Adding a colour

Add this to the renderer's variable declarations:

```text
string RED;
```

In its existing green-flag event, add this alongside the other colour assignments, before `draw_grid` and the `"start"` broadcast:

```text
RED = "#F54927";
```

Keep the renderer's startup order from Part Two: clear the pen, set the sizes and colours, draw the board, then broadcast `"start"`.

The snake's startup event now takes care of creating the apple list and requesting the first apple.

## Drawing the apple

Add this function below your existing drawing functions:

```text
define warp draw_apple() {
    if apple_location[1] == "" {
        return;
    }

    draw_square(
        apple_location[1] * SQUARE_SIZE,
        apple_location[2] * SQUARE_SIZE - (SQUARE_SIZE / 2),
        RED
    );
}
```

It uses the same coordinate conversion as the snake. If the apple's x item is empty, we return without drawing anything.

## Updating render

Replace `render` with:

```text
define warp render() {
    draw_snake();
    draw_apple();
}
```

Keep `draw_snake` exactly as it was: draw the new head green, then draw the expired tail position grey. Keep the `"render"` message receiver too.

We draw the apple afterwards because a newly spawned apple is allowed to use the cell the tail has just vacated. Drawing the apple last stops the grey square from painting over it.

When an apple is eaten, the new head paints that cell green. Its red pen mark is covered as part of the normal head drawing.

Remove `draw_starting_snake` and its `"draw starting snake"` receiver if they're still in your renderer. The current GitHub startup uses overlapping positions at `(0, 0)`, so we let its body unfold as it moves.

# Go test it out!

Save your files, compile the whole project, and open it in Scratch.

1. Click the green flag. A red apple should appear while the snake begins moving left.
2. Steer towards the apple. Its position should line up with the grid.
3. Eat it. The old red square should become the green head, and the snake should gain one square.
4. Keep moving. The grey square should follow the longer route, preserving the new length.
5. Check the next apple appears on an empty cell.
6. Eat several apples and try turning between them.
7. Click the green flag again. The length should reset to 5 and a fresh apple should appear.

For a repeatable first test, temporarily replace the `spawn(...)` call in the Apple's `"spawn"` receiver with:

```text
spawn(-7, 0);
```

With the default five-square startup, the snake will reach that first apple by travelling straight left. This also exercises growth when the queue wraps around. After eating, that same location is occupied, so the spawn function will pick another candidate. Restore the random starting coordinates afterwards.

You can show the `snake_length` monitor in Scratch to check that each apple adds exactly 1. The position list should always contain `2 * (snake_length + 1)` items.

This part adds apples and growth to Part Two's movement. Keep your test routes inside the board and give the body room to turn; wall and self-collision rules are a separate addition.
