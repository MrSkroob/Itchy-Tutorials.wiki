# Snake: Part Two — Giving the Snake a Body

I'm assuming you've finished Part One! You should have a grey board and a green square that you can move with WASD.

Today, we're going to give that square a body. We'll choose the snake's length at the start, then keep it that length while it moves.

# What we're doing

Our snake will start five squares long. It will keep moving when you release the keys, and you can steer it with WASD.

# What we'll learn

Storing coordinate pairs in a list, using a circular queue, and moving a drawn snake by adding its head and erasing its old tail.

# Recalling up to this point...

In Part One, we remembered the previous position so we could paint it grey again. Now, we want to keep several previous positions green.

Imagine a snake travelling to the right. Each step does two things:

1. Adds a square at the new head position.
2. Removes the square at the back.

The squares in between can stay where they are. They already form the snake's body!

We need a list of positions to tell us which squares still belong to the snake.

## Storing coordinates

Each position needs two numbers: an x coordinate and a y coordinate. We'll store them next to each other in one list.

For example, these positions:

| Position | x | y |
| --- | --- | --- |
| First | -2 | 0 |
| Second | -1 | 0 |
| Third | 0 | 0 |

would be stored as:

```text
[-2, 0, -1, 0, 0, 0]
```

> Scratch and Itchy lists start at **1**. The first pair is at list items 1 and 2, the second pair is at items 3 and 4, and so on.

## Making the list circular

We could keep adding positions to the end of the list and deleting them from the beginning. Instead, we'll reuse the same slots.

When we reach the last slot, we go back to the first one. That's the circular part of a **circular queue**.

For a snake of length `n`, we'll store `n + 1` coordinate pairs. The extra pair remembers a position that has just left the body, so the renderer can paint that cell grey.

A five-square snake therefore uses six pairs, or twelve list items. Five pairs describe its current body; one describes the cell to erase.

# Snake.itch

We're replacing the movement code from Part One. Replace the contents of `Snake/Snake.itch` with the following code blocks, in order.

## Defining our variables

Start with:

```text
shared number head_x;
shared number head_y;

shared number tail_x;
shared number tail_y;

shared list snake_part_locations;
shared number snake_length;

number head_pointer;
number tail_pointer;
number x_pointer;
number y_pointer;

string direction_queued;
number x_direction;
number y_direction;
number move_delay;
```

`head_x` and `head_y` still describe the head's grid position.

`snake_part_locations` holds our coordinate pairs. `snake_length` determines how many of those positions belong to the visible snake.

`head_pointer` identifies the slot containing the newest position. `tail_pointer` identifies the extra slot containing the position to erase. `tail_x` and `tail_y` are the coordinates from that extra slot.

> Here, a pointer is just a number identifying a slot. We're not working with memory addresses.

The renderer reads the shared head and tail coordinates. It also uses `snake_length` to draw the starting body once. The position list remains `shared`, as in the full project, for other sprites to use in later parts.

## Finding a coordinate pair

Our queue slots will be numbered from **0**, even though the list items start at **1**. We need to convert between the two.

Add this below the variable definitions:

```text
define warp normalise_pointer(pointer: number) {
    x_pointer = pointer * 2;
    y_pointer = x_pointer + 1;
    x_pointer += 1;
    y_pointer += 1;
}
```

Each slot takes up two list items. Multiplying by 2 gets us to the pair, and the extra 1 accounts for the list starting at 1.

| Queue slot | x item | y item |
| --- | --- | --- |
| 0 | 1 | 2 |
| 1 | 3 | 4 |
| 2 | 5 | 6 |
| 3 | 7 | 8 |

For example, `normalise_pointer(2)` sets `x_pointer` to 5 and `y_pointer` to 6. We can then read that position using `snake_part_locations[x_pointer]` and `snake_part_locations[y_pointer]`.

## Recording a new head position

Add this function next:

```text
define warp enqueue() {
    head_pointer = operator_mod(head_pointer + 1, snake_length + 1);

    normalise_pointer(head_pointer);
    snake_part_locations[x_pointer] = head_x;
    snake_part_locations[y_pointer] = head_y;

    tail_pointer = operator_mod(head_pointer + 1, snake_length + 1);

    normalise_pointer(tail_pointer);
    tail_x = snake_part_locations[x_pointer];
    tail_y = snake_part_locations[y_pointer];
}
```

`enqueue` means adding something to the queue. Here, we're recording the head's new position.

First, we move `head_pointer` to the next slot and write the new coordinates there. Then, we read the slot after it to find the position that needs erasing.

`operator_mod` gives us the remainder after division. With six slots:

```text
operator_mod(5 + 1, 6)
```

```
0, 1, 2, 3, 4, 5, 0, 1, 2, 3, 4, 5
```

is 0. That takes us from slot 5 back to slot 0.

> Notice the `snake_length + 1` in both calculations. We have six slots for a five-square snake, so both pointers need to wrap around after six slots.

The list stays the same size. We're replacing existing values rather than adding more items every time the snake moves.

## Choosing a direction

Add this function below `enqueue`:

```text
define warp update_direction() {
    if direction_queued == "left" and x_direction == 0 {
        x_direction = -1;
        y_direction = 0;
    } elseif direction_queued == "right" and x_direction == 0 {
        x_direction = 1;
        y_direction = 0;
    } elseif direction_queued == "up" and y_direction == 0 {
        y_direction = 1;
        x_direction = 0;
    } elseif direction_queued == "down" and y_direction == 0 {
        y_direction = -1;
        x_direction = 0;
    }
}
```

We'll move by adding `x_direction` to `head_x` and `y_direction` to `head_y`.

| Direction | `x_direction` | `y_direction` |
| --- | --- | --- |
| Left | -1 | 0 |
| Right | 1 | 0 |
| Up | 0 | 1 |
| Down | 0 | -1 |

The extra checks prevent the snake from immediately reversing into its own neck. If it's moving horizontally, it can turn up or down. If it's moving vertically, it can turn left or right.

`direction_queued` remembers the player's latest request. We'll apply it once per movement step.

## Reading the keyboard

Add this event:

```text
event event_whenbroadcastreceived(@message("controls")) {
    forever {
        if sensing_keypressed("a") {
            direction_queued = "left";
        }
        if sensing_keypressed("d") {
            direction_queued = "right";
        }
        if sensing_keypressed("w") {
            direction_queued = "up";
        }
        if sensing_keypressed("s") {
            direction_queued = "down";
        }
    }
}
```

This script keeps checking the keyboard while the movement script waits between steps. A short key press can therefore be remembered until the next step.

Releasing the key doesn't clear `direction_queued`, so the snake keeps travelling in its current direction.

## Starting the snake

Finally, add this event:

```text
event event_whenbroadcastreceived(@message("start")) {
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
    data_deletealloflist(snake_part_locations);
    for i = 0, snake_length + 1, 1 {
        data_addtolist(0, snake_part_locations);
        data_addtolist(0, snake_part_locations);
    }

    event_broadcast(@message("controls"))
}
```

There's quite a bit here. Let's break it down.

### Creating the starting body

We start the head at `(0, 0)`, pointing right. The body stretches out to its left.

For `snake_length = 5`, our initial queue looks like this:

| Queue slot | Saved position | Role |
| --- | --- | --- |
| 0 | (-5, 0) | Extra position to erase |
| 1 | (-4, 0) | Back of the visible snake |
| 2 | (-3, 0) | Body |
| 3 | (-2, 0) | Body |
| 4 | (-1, 0) | Body |
| 5 | (0, 0) | Head |

That's why `head_pointer` starts at `snake_length`: the last slot contains the head. `tail_pointer` starts at 0, which is our extra position.

### Moving one step

```
event event_whenbroadcastreceived(@message("controls"))() {
    forever {
        if direction_queued == "left" and x_direction == 0 {
            x_direction = -1;
            y_direction = 0;
        } elseif direction_queued == "right" and x_direction == 0 {
            x_direction = 1;
            y_direction = 0;
        } elseif direction_queued == "up" and y_direction == 0 {
            y_direction = 1;
            x_direction = 0;
        } elseif direction_queued == "down" and y_direction == 0 {
            y_direction = -1;
            x_direction = 0;
        }

        head_x += x_direction;
        head_y += y_direction;
        enqueue();
        event_broadcastandwait(@message("render"));
        control_wait(move_delay);
    }
}
```

Each time around the movement loop, we:

1. Wait for the next step.
2. Apply the queued direction, if that turn is allowed.
3. Check whether the next position is within our movement limits.
4. Move the head, update the queue, draw the new head, and erase the old tail.

If the next step would leave the board, we skip it. We keep reading the keyboard, so the snake can turn away from the edge.

### Following the first step

The head moves from `(0, 0)` to `(1, 0)`. `head_pointer` wraps from slot 5 to slot 0, and we store `(1, 0)` there.

`tail_pointer` then moves to slot 1, containing `(-4, 0)`. That cell has just left the body, so we'll paint it grey.

The visible snake now occupies `(-3, 0)`, `(-2, 0)`, `(-1, 0)`, `(0, 0)`, and `(1, 0)`. Still five squares!

# Renderer.itch

Now we need to draw the starting body, then update its two ends as the snake moves.

## Removing the old position variables

In `Renderer/Renderer.itch`, remove these declarations from Part One:

```text
number previous_x;
number previous_y;
```

The queue now remembers the old positions for us.

Keep `draw_square`, `draw_grid`, and the other variable declarations from Part One.

## Drawing the starting body

Add this function below `draw_grid`:

```text
define warp draw_starting_snake() {
    for i = 0, snake_length, 1 {
        draw_square(
            (head_x - i) * SQUARE_SIZE,
            head_y * SQUARE_SIZE - (SQUARE_SIZE / 2),
            GREEN
        );
    }
}
```

This draws our initial row of green squares, starting at the head and working left along the body. It matches the positions we put into the queue.

Add a receiver for the message sent at the end of the snake's initialisation:

```text
event event_whenbroadcastreceived(@message("draw starting snake")) {
    draw_starting_snake();
}
```

We draw the complete starting body **once**. After that, its green pen marks stay on the board as the head moves away.

## Drawing the head and erasing the tail

Add this function below `draw_starting_snake`:

```text
define warp draw_snake() {
    draw_square(
        head_x * SQUARE_SIZE,
        head_y * SQUARE_SIZE - (SQUARE_SIZE / 2),
        GREEN
    );

    draw_square(
        tail_x * SQUARE_SIZE,
        tail_y * SQUARE_SIZE - (SQUARE_SIZE / 2),
        GREY
    );
}
```

This is the same drawing method as the source code: draw a green square at the new head, then a grey square at the position that has just left the body.

The grey square follows the head along its old route, `snake_length` movement steps behind. The green squares between them remain on the board and form the body. Each step adds one square at the front and removes one from the back, keeping the length fixed.

The queue tells us where to put the grey square. The renderer only needs `head_x`, `head_y`, `tail_x`, and `tail_y` for each movement update. It makes two calls to `draw_square`, regardless of the snake's length.

We multiply the coordinates by `SQUARE_SIZE` and use the same y offset as Part One to line everything up with the board.

## Updating render

Replace Part One's `render` function with:

```text
define warp render() {
    draw_snake();
}
```

Keep the existing message receiver:

```text
event event_whenbroadcastreceived(@message("render")) {
    render();
}
```

## Updating the green-flag event

Replace the renderer's green-flag event with this version:

```text
event event_whenflagclicked() {
    looks_hide();
    pen_penUp();
    pen_clear();

    SQUARE_SIZE = 20;
    GREEN = "#11D18C";
    GREY = "#525252";

    draw_grid(0, 0, 11, 8);
    event_broadcast(@message("start"));
}
```

We've removed the assignments to `previous_x` and `previous_y`. Everything else starts in the same order as before: draw the board, then start the snake.

# Choosing the length

Find this line in `Snake.itch`:

```text
snake_length = 5;
```

Try changing 5 to 3, or 8. The queue size and drawing loop both use this variable, so you don't need to change them separately.

For this starting layout, use a whole number from **1 to `MAX_X + 1`**. With our current grid, that's 1 through 11. The starting body extends left from `(0, 0)`, so it needs to fit on that side of the board.

This value stays fixed while the game runs. Changing it here chooses the starting length for the next time you click the green flag.

# Go test it out!