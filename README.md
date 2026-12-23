# Satellite Dish: Building Guide

The Satellite Dish connects to a launched satellite so you can move it and view
its 3D terrain scan. It is a tall multiblock: a foundation with the controller, four
frame supports, and a bowl-shaped reflector with a feedhorn in the middle.

To launch a satellite first, see the
[Launch Guide](https://github.com/nolansaada2008-a11y/eyes-in-the-skies-directions#readme).

## What you need

| Part | Amount |
|---|---|
| Satellite Dish Controller | 1 |
| Satellite Casing | 8 (one may be replaced by an energy hatch) |
| HV Energy Hatch | 1 |
| Tungsten Steel Frame Box (GregTech) | 20 |
| Dish Reflector Panel | 109 |
| Feedhorn | 1 |

The structure is 11 blocks wide and 11 blocks tall. It needs open space around
it, and it works in any facing direction since the reflector is symmetrical.

## 1. Foundation (ground level)

Place the controller on the ground. Surround it with 8 Satellite Casings. You
can replace **one** casing with an HV Energy Hatch, which powers the scans.

```
C C C
C D C     D = Dish Controller
C C C     C = Satellite Casing (one can be an energy hatch)
```

## 2. Supports (1 to 5 blocks above the controller)

Build four columns of Tungsten Steel Frame Boxes, each 5 blocks tall, in the
corners of the 3x3 above the foundation. The center stays empty.

```
F . F
. . .     F = Tungsten Steel Frame Box (5 tall)
F . F
```

## 3. Reflector (6 to 10 blocks above the controller)

The reflector is five layers of Dish Reflector Panels (`#`), with the
Feedhorn (`F`) in the middle of layer 2. Each diagram is a view from above;
`.` is air. Build from layer 1 upward.

**Layer 1 (6 above the controller): 9 panels, rests on the supports**
```
. . . . . . . . . . .
. . . . . . . . . . .
. . . . . . . . . . .
. . . . . . . . . . .
. . . . # # # . . . .
. . . . # # # . . . .
. . . . # # # . . . .
. . . . . . . . . . .
. . . . . . . . . . .
. . . . . . . . . . .
. . . . . . . . . . .
```

**Layer 2 (7 above): 16 panels and the Feedhorn**
```
. . . . . . . . . . .
. . . . . . . . . . .
. . . . . # . . . . .
. . . . # # # . . . .
. . . # . . . # . . .
. . # # . F . # # . .
. . . # . . . # . . .
. . . . # # # . . . .
. . . . . # . . . . .
. . . . . . . . . . .
. . . . . . . . . . .
```

**Layer 3 (8 above): 32 panels**
```
. . . . . . . . . . .
. . . . # # # . . . .
. . . # # . # # . . .
. . # # . . . # # . .
. # # . . . . . # # .
. # . . . . . . . # .
. # # . . . . . # # .
. . # # . . . # # . .
. . . # # . # # . . .
. . . . # # # . . . .
. . . . . . . . . . .
```

**Layer 4 (9 above): 24 panels**
```
. . . . # # # . . . .
. . . # . . . # . . .
. . # . . . . . # . .
. # . . . . . . . # .
# . . . . . . . . . #
# . . . . . . . . . #
# . . . . . . . . . #
. # . . . . . . . # .
. . # . . . . . # . .
. . . # . . . # . . .
. . . . # # # . . . .
```

**Layer 5 (10 above, the rim): 28 panels**
```
. . . . # # # . . . .
. . # # . . . # # . .
. # . . . . . . . # .
. # . . . . . . . # .
# . . . . . . . . . #
# . . . . . . . . . #
# . . . . . . . . . #
. # . . . . . . . # .
. # . . . . . . . # .
. . # # . . . # # . .
. . . . # # # . . . .
```

Total: 109 panels and 1 feedhorn.

## 4. Power

Scanning draws **480 EU/t**, plus 120 EU/t for every 1000 blocks between the dish
and the target, for about 14 seconds. The energy hatch has to supply that
amount, or the scan fails. After a scan, the dish needs a 5-minute cooldown.

## 5. Using the dish

1. Right-click the controller. If it says the structure is incomplete, the chat
   or log shows which part is wrong.
2. Type the ID of a launched satellite and press **Connect**.
3. Enter target X and Z coordinates. **Move** points the satellite there, and
   **Begin Recon** starts a scan.
4. When the scan finishes, the 3D terrain map appears in the window. Drag to rotate, scroll to zoom.

## Troubleshooting

- **"Structure incomplete":** the controller checks the foundation, supports and
  reflector in turn. Check the frames are Tungsten Steel and that every `#` is a
  panel.
- **"This dish isn't connected to a satellite":** enter the ID and press Connect first.
- **"No satellite with that ID is in orbit":** the ID is mistyped, or the satellite has not reached orbit yet.
