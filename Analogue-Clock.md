Even though this tutorial was written after the snake tutorials, this is intended to be done before that. 

AS ALWAYS, download the [Clock template](https://github.com/MrSkroob/Itchy-Tutorials/blob/main/Clock/Template.zip). You should know how to extract it in VSCode by now.

Again, the [finished source](https://github.com/MrSkroob/Itchy-Tutorials/tree/main/Clock/Source) is available. 

# What we're doing

We're making an analogue clock with an hour hand, a minute hand, and a red second hand. It'll read your device's current time and update itself.

The rim, tick marks, and hands will all be drawn with the pen.

# What we'll learn

MATHS in Scratch - drawing a clock with sine and cosine.

# Sprite1.itch

Open `Sprite1/Sprite1.itch`. All our code goes here. You can leave `Stage/Stage.itch` empty.

## Choosing a pen style

Our second hand should look different from our hour hand. The small tick marks should look different from the large ones too.

We could keep setting the pen size and colour before every drawing operation. Instead, let's give each combination a name.

Add this procedure:

```text
define set_pen_style(pen_style: string) {
    if pen_style == "rim" {
        pen_setPenSizeTo(2);
        pen_setPenColorToColor("#000000");
    } elseif pen_style == "secondary rim" {
        pen_setPenSizeTo(1);
        pen_setPenColorToColor("#353535");
    } elseif pen_style == "second" {
        pen_setPenSizeTo(2);
        pen_setPenColorToColor("#ff0000");
    } elseif pen_style == "minute" {
        pen_setPenSizeTo(4);
        pen_setPenColorToColor("#000000");
    } elseif pen_style == "hour" {
        pen_setPenSizeTo(4);
        pen_setPenColorToColor("#000000");
    }
}
```

Now, calling `set_pen_style("second")` gives us a thin red pen. Calling `set_pen_style("hour")` gives us a thicker black pen.

These are just strings we've chosen. They aren't special Itchy keywords.

> The hour and minute styles currently have the same settings. Keeping separate names lets us change one later without changing the other.

## Drawing a hand

A clock hand is a line starting at the centre, pointing in a particular direction.

Scratch's directions line up quite nicely with a clock:

| Direction | Where it points | Clock position |
| --- | --- | --- |
| 0 degrees | Up | 12 |
| 90 degrees | Right | 3 |
| 180 degrees | Down | 6 |
| 270 degrees, equivalent to -90 | Left | 9 |

We'll describe the hand's position as a fraction of one complete turn, then multiply it by 360 to get its direction.

Add this below `set_pen_style`:

```text
define warp draw_hand(
    x: number,
    y: number,
    pen_style: string,
    percent: number,
    length: number
) {
    motion_gotoxy(x, y);
    set_pen_style(pen_style);
    motion_pointindirection(percent * 360);
    pen_penDown();
    motion_movesteps(length);
    pen_penUp();
}
```

`x` and `y` give us the centre of the clock. `length` determines how far the hand reaches, and `pen_style` chooses its appearance.

Despite its name, `percent` takes a fraction: **0.25**, rather than 25, means a quarter of a turn.

For example:

```text
draw_hand(0, 0, "second", 0.25, 90);
```

draws a red hand from the centre of the stage towards 3 o'clock. A quarter of 360 degrees is 90 degrees.

> This is an example call. We'll put the calls that actually run inside another procedure shortly.

We lift the pen afterwards so that returning to the centre for the next hand won't leave another line.

## Drawing the tick marks

There are 60 second positions around a clock. A complete turn is 360 degrees, so the gap between them is:

```text
360 / 60 = 6 degrees
```

The 12 hour positions are 30 degrees apart.

Let's write one procedure that can draw either set of marks. Add this below `draw_hand`:

```text
define warp draw_dividers(
    x: number,
    y: number,
    pen_style: string,
    radius: number,
    divider_length: number,
    step: number
) {
    set_pen_style(pen_style);

    for i = 0, 360, step {
        pen_penUp();
        motion_gotoxy(x, y);
        motion_pointindirection(i);
        motion_movesteps(radius);
        pen_penDown();
        motion_movesteps(-divider_length);
    }

    pen_penUp();
}
```

Each time around the loop, we move to the centre and point in a new direction. We travel out to the rim with the pen lifted, then draw a short line back towards the centre.

The negative distance in `motion_movesteps(-divider_length)` makes us move backwards along the direction we're facing.

`step` is the angle between marks. A step of 6 draws 60 marks; a step of 30 draws 12.

> The loop stops before 360. Since 360 degrees points in the same direction as 0, drawing both would repeat the first mark.

`warp` lets the loop draw its marks without the usual screen refresh between iterations. We want a clock face to appear, not a demonstration of someone painstakingly drawing one.

## Drawing the rim

We need a circle around the tick marks. This is where the maths comes in.

For a circle centred at `(x, y)`, we can find a point on its rim using:

```text
point_x = x + radius * sin(angle)
point_y = y + radius * cos(angle)
```

Here, the angle starts at the top and increases clockwise, matching Scratch's directions. The sine and cosine operations use degrees.

You don't need to have memorised trigonometry to follow what we're doing. For a circle centred at `(0, 0)` with radius 100, these are four of its points:

| Angle | x coordinate | y coordinate |
| --- | --- | --- |
| 0 | 0 | 100 |
| 90 | 100 | 0 |
| 180 | 0 | -100 |
| 270 | -100 | 0 |

Sine and cosine also give us the positions between those four points. By visiting lots of nearby positions with the pen down, we can draw the circle.

Add this procedure below `draw_dividers`:

```text
define warp draw_circle(x: number, y: number, radius: number) {
    motion_gotoxy(x, y);
    motion_pointindirection(0);
    motion_movesteps(radius);
    set_pen_style("rim");
    pen_penDown();

    for i = 0, 360, 1 {
        motion_gotoxy(
            x + radius * operator_mathop(i, "sin"),
            y + radius * operator_mathop(i, "cos")
        );
    }

    pen_penUp();
}
```

We first move to the top of the circle with the pen lifted. Then we put the pen down and visit the points for angles 0 through 359.

`operator_mathop(i, "sin")` calculates the sine of `i`. Swapping `"sin"` for `"cos"` calculates its cosine.

> Why sine for x and cosine for y? At 0 degrees, sine is 0 and cosine is 1. That puts us directly above the centre, which is where 12 belongs.

# Putting the clock together

We've got our drawing tools. Now let's use them.

Add this below `draw_circle`:

```text
define draw_clock(hour: number, minute: number, second: number) {
    draw_circle(0, 0, 100);
    draw_dividers(0, 0, "secondary rim", 100, 5, 6);
    draw_dividers(0, 0, "rim", 100, 10, 30);

    draw_hand(0, 0, "second", second / 60, 90);
    draw_hand(0, 0, "minute", (minute / 60) + ((second / 60) / 60), 90);
    draw_hand(0, 0, "hour", (hour / 12) + ((minute / 60) / 12) + (((second / 60) / 60) / 12), 60);
}
```

The clock has a radius of 100. Its small marks reach 5 units inwards, and its large marks reach 10 units inwards.

The second and minute hands are both 90 units long. The hour hand is shorter, at 60.

The large marks are drawn over the small marks at the hour positions. The hands are drawn afterwards so they appear over the clock face.

## Working out the hand positions

The second hand completes one turn every 60 seconds. That's why its fraction of a turn is `second / 60`.

The minute hand is slightly more interesting. At 15 minutes, it's a quarter of the way around. But at 15 minutes and 30 seconds, it should be a little further along.

Its position includes both parts:

```text
(minute / 60) + ((second / 60) / 60)
```

`second / 60` is the fraction of the current minute that has passed. Dividing that by 60 converts it into a fraction of the minute hand's complete turn.

The hour hand uses the same idea. It includes the hours, plus the fractions contributed by the minutes and seconds:

```text
(hour / 12) + ((minute / 60) / 12) + (((second / 60) / 60) / 12)
```

At 3:30, the hour hand should be halfway between 3 and 4. Using only `hour / 12` would leave it pointing directly at 3 until the next hour.

> What about 24-hour time? At 13:00, the calculated direction is 390 degrees. That's one full turn plus 30 degrees, so it points at 1 as expected.

# Reading the current time

Finally, add this event at the bottom of `Sprite1.itch`:

```text
event event_whenflagclicked() {
    looks_hide();
    pen_penUp();

    forever {
        pen_clear();
        draw_clock(
            sensing_current("hour"),
            sensing_current("minute"),
            sensing_current("second")
        );
    }
}
```

We hide the sprite's costume so we only see its pen drawing. The pen starts lifted, ready to move to the first point.

`sensing_current` reads your device's current hour, minute, and second. Each time around the loop, we clear the previous drawing and redraw the clock with those values.

Unlike the snake, where we kept the old pen marks to form the body, here we redraw the whole clock. Otherwise, every previous hand position would stay on the board.

The second hand advances in one-second steps. The minute and hour hands include the seconds in their calculations, so their positions update along with it.

# Go test it out!

Save your file, compile the whole project, and open it in Scratch.

1. Click the green flag. You should see a round clock face with 60 tick positions and three hands.
2. Check that the longer marks appear at the 12 hour positions.
3. Watch the red second hand advance clockwise.
4. Compare the clock with your device's time. The hour hand should sit between hour marks when part of an hour has passed.
5. Click the green flag again. The old drawing should clear and the clock should resume showing the current time.

For an easier check of the hand positions, temporarily replace the live `draw_clock(...)` call with:

```text
draw_clock(3, 30, 0);
```

Keep that call inside the loop after `pen_clear()`. The minute hand should point down at 6, the second hand should point up at 12, and the hour hand should be halfway between 3 and 4.

Restore the live-time call when you're done.

Try changing the hand colours or lengths in `set_pen_style` and `draw_clock`. You can also change the rim radius and both divider radii together to resize the face.
