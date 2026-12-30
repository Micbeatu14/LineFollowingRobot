# Line-Following Robot

HCS12 assembly for a two-motor robot that follows a line using five light sensors. When its front bumper hits something, it backs up, turns and looks for the line again.

**Built:** Fall 2025, for a university microprocessor course. It targets the Freescale MC9S12C32.

## How it works

The main loop repeats four steps:

1. Turn on the guider LEDs and read the five sensors through one analog input, one sensor at a time.
2. Turn the LEDs off.
3. Show the battery voltage and current state on the LCD.
4. Run the code for the current state, which sets the motors and picks the next state.

Each sensor reading is compared with a baseline and a tolerance set during testing. That tells the robot whether it is on the line, drifting, or at a turn.

## States

| State | What the robot does |
|---|---|
| `ALL_STOP` | Waits for the front bumper to be pressed |
| `START` | Starts driving when the bumper is released |
| `FWD` | Drives forward and checks the bumper and sensors |
| `LEFT_TRN`, `RIGHT_TRN` | Turns when a side sensor picks up the line |
| `LEFT_ALIGN`, `RIGHT_ALIGN` | Makes a small correction when the robot drifts |
| `REV_TRN` | After a bump, backs up and turns until the front sensor finds the line |

## Hardware used

| Part | Connection |
|---|---|
| Motor direction | Port A, bits 0 and 1 |
| Motor on/off | Port T, bits 4 and 5 |
| Sensor select and LEDs | Port A, bits 2 to 5 |
| Sensor reading | Analog input AN1 |
| Battery voltage | Analog input AN0 |
| LCD | Port B for data, Port J for control |

## Build

Create an HCS12 absolute assembly project for the MC9S12C32 in Freescale CodeWarrior, which supplies `derivative.inc`, and use `src/main.asm` as the main source file.

## Known issues

- The rear bumper check reads the same input as the front one, so it never triggers.
- `RIGHT_TRN` is missing a return, so the robot goes back to driving forward on the next pass instead of waiting for the front sensor.

## Credits

The number conversion routines `int2BCD` and `BCD2ASC` are by Peter Hiscocks. The LCD, delay and other utility routines are reused from earlier course labs.
