If you have ArfBotOS running and want to test out the robot, follow the instructions below to create your first program. Additionally, you will need to have tuned the drives and mastered the robot before proceeding. Please follow the relevant procedure located in the sub-folders of the [Robots](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots) directory. For the AR4 robot, those documents are located [here](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots/AR4).

## HMI
ArfBotOS host a web-based HMI to make it convenient to program and control from any device. If you followed the installation procedure, the website for ArfBotOS should be http://arfbot:8080/webvisu.htm

## Homing
1. Navigate to the the HMI and enable the robot by pressing the *Enable* button on the top left. This will send the enable signal to the Teensy drive controller.

2. Make sure the robot has enough space to move and home the robot by pressing the *Home* button. Once the robot finishes homing the green *Homed* light will illuminate. 

3. Once the robot is homed it should end up with all axes at the 0 degree position. _Note: change `Flag 44` on the Programs screen if you would like the robot to take pose 2 after homing._

## Jogging
1. Navigate to the *JOGGING* screen and notice the *Pose* buttons on the left side. There are 5 dedicated position registers for storing pose positions. Two of these positions are initialized when ArfBotOS boots for the first time. Press **Pose 1** to move the robot. *Note: the pose positions can be found on the PROGRAMS screen in Stored Positions 34-38*
2. Enable the jog function from the [SMC_GroupJog2](https://help.codesys.com/webapp/oRbtGm-DGxt4wWfMHA8h3H12Jpw%2FSMC_GroupJog2;product=SM3_Robotics;version=4.5.1.0) faceplate by pressing the *Enable* button. The *Busy* light will illuminate indicating the function block is ready.
3. Switch to the **TCS** (Tool Center Point) coordinate system using the *CoordSystem* dropdown.
4. Press the *Forward[0]* button to move the TCS in the *X+* position. See the list below for the other axes.
- `Forward[0]` **X+**
- `Forward[1]` **Y+**
- `Forward[2]` **Z+**
- `Forward[3]` **P+** (pitch)
- `Forward[4]` **Y+** (yaw)
- `Forward[5]` **R+** (roll)  

*Note: if you are unfamiliar with Euler angles, study [this](https://en.wikipedia.org/wiki/Euler_angles) page. Additionally, search Youtube and other sites on information about 6-axis robot coordinate systems.

## Demo Programs
On initialization for the first time, ArfBotOS will load demo programs into the memory. Hint: you can delete and modify these programs as you like. You can restore ArfBotOS back to factory by clearing `Flag 49` and restarting.  
![image](https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/hmi-programs-flag-initialized.JPG)

1. From the *Main* HMI screen, select the PCS1 Corners program and press start.
2. The robot will begin moving to the PCS_1 Coordinate system and will run the TCP along all for corners and the return to Pose 2.  
![image](https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/hmi-main-pcs-corners.JPG)

## Command Processors
Each line on the *PROGRAMS* screen is a command. Pick a type, fill in the dialog, and ArfBotOS stores a space-separated command string. When you press Start, the orchestrator walks the program and hands each command to the matching processor. Disabled slots are skipped. A program has 50 command slots (0-49) and you can store 20 programs (0-19).

You normally build these from the HMI rather than typing the strings by hand. The strings below are what the program list stores, and they are what the factory demo programs use.

### Move Processor
Moves the robot with SoftMotion group motion. Direct (`DIR`) is point-to-point (joint interpolation). Linear (`LIN`) is a straight line in cartesian space. Circular (`CIR`) is an arc.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/coordinate-system-direct-vs-linear.JPG" alt="direct vs linear" width="600"/>

Format:

```
DIR|LIN|CIR  ABS|REL  <speed>  <frame>  LIT <X> <Y> <Z> <A> <B> <C>
DIR|LIN|CIR  ABS|REL  <speed>  <frame>  VAR STO|VIS <index>
```

Circular moves append a second point after the first:

```
...  BOR|CEN|RAD  CLW|CCW  LIT <X> <Y> <Z> <A> <B> <C>
...  BOR|CEN|RAD  CLW|CCW  VAR STO|VIS <index>
```

| Token | Meaning |
| --- | --- |
| `DIR` / `LIN` / `CIR` | Direct, linear, or circular |
| `ABS` / `REL` | Absolute in that frame, or incremental from the current TCP |
| speed | mm/s in cartesian frames, deg/s in `ACS` |
| `ACS` | Axis (joint) space |
| `MCS` | Machine coordinate system |
| `PC1` / `PC2` | Part coordinate systems (offsets in stored positions 48 and 47) |
| `TCS` | Tool coordinate system |
| `WCS` / `ICS` | World / interpolator frames |
| `LIT` | Literal X Y Z A B C (mm and deg) |
| `VAR STO n` | Use stored position *n* (0-49) |
| `VAR VIS n` | Use vision register *n* (0-49) |
| `BOR` / `CEN` / `RAD` | Circular: border point, center, or radius |
| `CLW` / `CCW` | Clockwise / counter-clockwise |

Examples from the factory programs:

```
DIR ABS 50.0 ACS VAR STO 35
DIR ABS 50.0 MCS VAR STO 42
DIR ABS 50.0 PC1 VAR VIS 0
DIR ABS 050 PC1 LIT 0 0 0 0 0 0
LIN REL 20.0 TCS LIT 0.0 0.0 25.0 0.0 0.0 0.0
LIN REL 100 TCS LIT 0.0 200.0 0.0 0.0 0.0 0.0
LIN ABS 70.0 TCS LIT 0.0 0.0 0.0 0.0 0.0 -45.0
CIR REL 10 MCS LIT 250.0 0.0 500.0 0.0 45.0 180.0 BOR CLW LIT 250.0 0.0 500.0 0.0 45.0 180.0
```

`PCS1 Corners` is a good first move program: it goes to the PC1 origin, walks a rectangle in TCS, then returns to a joint pose. Teach PC1 (stored position 48) to the board before you run it.

### Vision Processor
Talks to the vision socket server on the Pi (or a remote vision Pi). Calibration, capture, and locate all share width, height, and timeout, then add type-specific fields. Keep cal, ROI, templates, and Locate on the **same** width x height — the HQ camera changes field of view with size. Full theory, calibration, ROI, and templates are on the [Vision](Vision) wiki page.

| Type | Command string |
| --- | --- |
| Calibrate | `CAL <W> <H> <timeout> <checker mm> <X count> <Y count>` |
| Capture | `CAP <W> <H> <timeout>` (`ACQ` is still accepted as a legacy alias) |
| Locate | `LOC <W> <H> <timeout> <max parts> <max overlap> <min score> <angle +/-deg> <vision register> <template> <script>` |

- `timeout` is seconds for the socket call
- Locate writes `cx` / `cy` / `a` into the chosen vision register (0-49)
- Templates live in `/var/opt/codesys/PlcLogic/Application/Vision/Templates`
- Default script is `FastTemplateMatching.py`

Factory examples:

```
CAL 2016 2000 60 25.0 6 9
CAP 640 400 60
LOC 640 400 15 1 0.0 0.6 180.0 0 Pen.jpg FastTemplateMatching.py
LOC 640 400 60 1 0.0 0.8 30.0 10 Template.jpg FastTemplateMatching.py
```

**Vision Pick and Place** locates `Pen.jpg` into vision register 0, tweaks that register with a VarSet, then `DIR ABS 50.0 PC1 VAR VIS 0` to move over the part.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-image-result-cmd.JPG" alt="locate command" width="600"/>

### CNC Processor
The CNC processor runs a [DIN 66025](https://content.helpme-codesys.com/en/CODESYS%20SoftMotion/_sm_cnc_din66025_basics.html) file through the SoftMotion interpolator. Put the `.cnc` file in the application's `_cnc` folder (`Codesys/_cnc/` in the repo). On the *PROGRAMS* screen, add a **CNC** command whose string is just the filename, for example `CNC_FromFile.cnc`.

On first init, the **Cnc Validation** program moves to pose 34 and then runs a CNC file. A full "Hello, World." trace (Fusion CAM + post processor + generated `.cnc`) lives in [Projects/HelloWorld-CNC](https://github.com/dalethomas81/ArfBotOS/tree/main/Projects/HelloWorld-CNC).  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/Fusion360-Computer-Aided-Manufacturing-Helloworld.png" alt="Fusion Hello World CAM" width="600"/>

#### M-codes
The interpolator acknowledges each M-code before the path continues. `M0` is internal (reset the ack) and is not something you put in a program. The ranges you can use are:

| M-codes | Action | Index |
| --- | --- | --- |
| `M200`–`M215` | Wait until digital **input** 0–15 is TRUE | input = M − 200 |
| `M300`–`M315` | **Set** digital output 0–15 TRUE | output = M − 300 |
| `M400`–`M415` | **Clear** digital output 0–15 FALSE | output = M − 400 |
| `M500`–`M549` | Wait until **flag** 0–49 is TRUE, then set that flag FALSE | flag = M − 500 |

Wait codes hold the interpolator until the bit is TRUE. Input wait (`M200`–`M215`) leaves the input alone. Flag wait (`M500`–`M549`) **clears the flag** when it continues, so the next wait on the same flag blocks again until something sets it TRUE. Set/clear output codes write the bit and continue immediately.

*Note: factory pick-and-place uses digital output 0 as the gripper (`DIG 0 1.0` open, `DIG 0 0.0` close), so `M300` is the CNC equivalent of open and `M400` of close. Raise a flag from the PROGRAMS screen, a VarSet `FLG n 1`, or a Logic `FLAG n 1` to release an `M5xx` wait — CNC consumes it.*

#### Example CNC
This is the same pattern as the Fusion Hello World setup: set output 0, wait for input 0, treat the current TCP as the origin, feed a short line, then clear output 0. Copy it to `_cnc/ExampleMCodes.cnc` and use `ExampleMCodes.cnc` as the CNC command string.

```
( Example CNC using ArfBotOS M-codes )
N000 M300                     ( set output 0 TRUE )
N010 M200                     ( wait until input 0 is TRUE )
N020 G56 X0 Y0 Z0 A0 B0 C0    ( current TCP = decoder origin )
N030 G01 X50 Y0 Z0 F30        ( feed 50 mm in X )
N040 M400                     ( clear output 0 )
N050 M500                     ( wait until flag 0 is TRUE, then clear it )
N060 G53                      ( reset decoder coordinate system )
```

Useful G-codes in these files:

- `G00` rapid / `G01` feed (`F` is mm/s)
- `G02` clockwise / `G03` counter-clockwise
- `G17` XY plane / `G18` ZX / `G19` YZ
- `G90` absolute / `G91` incremental
- `G53` reset decoder coordinate system / `G54` absolute offset / `G55` relative offset / `G56` set offset to the current TCP

See also [coordinate shift](https://content.helpme-codesys.com/en/CODESYS%20SoftMotion/_sm_cnc_din66025_coordinate_shift.html).

### Variable Processor
Writes stored positions, vision registers, or flags. This is how you set the TCP offset, shift a located part, or raise a flag for a later Logic / CNC wait.

Stored positions and vision registers use one operator per axis (X Y Z A B C):

```
STO|VIS  <index>  <op> <X>  <op> <Y>  <op> <Z>  <op> <A>  <op> <B>  <op> <C>
FLG  <index>  <0|1>
```

| Operator | Meaning |
| --- | --- |
| `E` | Equals (replace the axis with this value) |
| `A` | Add |
| `S` | Subtract |
| `M` | Multiply |
| `N` | No change (leave that axis alone) |
| `D` | Divide |

`FLG n 1` sets flag *n* TRUE, `FLG n 0` clears it. Flags, stored positions, vision registers, and numeric registers are all 0-49.

Reserved stored positions (also listed on the PROGRAMS screen):

| Index | Use |
| --- | --- |
| 34-38 | Pose 1-5 (jogging buttons) |
| 43 | Speed / accel / jerk factors |
| 44 | Homing offsets |
| 45 | CNC decoder start position |
| 46 | TCP (tool) offset |
| 47 | PC2 offset |
| 48 | PC1 offset |
| 49 | MCS offset |

Examples:

```
STO 46 E 0.0 E 0.0 E 0.0 E 0.0 E 0.0 E 90.0
STO 46 E 0.0 E 0.0 E 70.0 E 0.0 E 0.0 E 0.0
VIS 0 M -1.0 M -1.0 E -20.0 M -1.0 N 0.0 N 0.0
FLG 3 1
```

The `VIS 0 ...` line from Vision Pick and Place multiplies X and Y by -1, sets Z to -20, multiplies A by -1, and leaves B and C alone so the located pose lines up with the TCP. Setting stored position 46 is how you apply a tool offset before TCS moves.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/programs-tcp-offset.JPG" alt="TCP offset" width="600"/>

### Logic Processor
Evaluates a condition and then runs a THEN (and optional ELSE) action. This is jumps, program calls, counters, registers, flags, and digital outputs — the flow control for a program.

```
IF PASS THEN <action>
IF INPUT|REGISTER|COUNTER|FLAG <index> EQU|GRT|LES|GRE|LEQ <value> THEN <action> ELSE <action>
```

| IF | Meaning |
| --- | --- |
| `PASS` | Always true (unconditional). No index or compare. |
| `INPUT n` | Digital input *n* (0-15) |
| `REGISTER n` | Numeric register *n* (0-49) |
| `COUNTER n` | Counter *n* (0-49) |
| `FLAG n` | Flag *n* (0-49) |

| Compare | Meaning |
| --- | --- |
| `EQU` | Equal |
| `GRT` | Greater than |
| `LES` | Less than |
| `GRE` | Greater or equal |
| `LEQ` | Less or equal |

| Action | Meaning |
| --- | --- |
| `NOP` | Do nothing |
| `JUMP n` | Continue at command slot *n* in this program (0-49) |
| `CALL n` | Run program *n* (0-19), then return |
| `OUTPUT n v` | Set digital output *n* to *v* (0 or 1) |
| `CNTUP n` / `CNTDN n` / `CNTRST n` | Increment, decrement, or reset counter *n* |
| `REGISTER n v` | Write *v* into register *n* |
| `FLAG n v` | Write *v* into flag *n* |

`JUMP` uses the command **slot index**, including disabled slots. In Pick and Place Euler Angle Tool, command 2 is empty, `IF REGISTER 40 EQU 0 THEN JUMP 5 ELSE JUMP 12` picks the pick vs place half of the same program, and `IF PASS THEN JUMP 16` skips the unused half.

Examples from the factory programs:

```
IF PASS THEN JUMP 16
IF PASS THEN CALL 0
IF PASS THEN REGISTER 40 0
IF REGISTER 40 EQU 0 THEN JUMP 5 ELSE JUMP 12
IF INPUT 1 EQU 1 THEN OUTPUT 1 1 ELSE OUTPUT 1 0
IF INPUT 1 EQU 1 THEN CNTUP 1 ELSE CNTUP 2
IF COUNTER 2 GRE 10 THEN NOP ELSE JUMP 0
IF COUNTER 7 EQU 0 THEN NOP ELSE JUMP 7
```

**Logic Validation** is the smallest demo of input/output, counters, and a loop. **Euler Angles Demo** uses `CALL 0` plus counters to step through TCP-offset variants.

### Pause Processor
Waits for a TIME, then continues. The command string is a single IEC time literal.

```
T#1s
T#500ms
T#2s500ms
```

Vision Pick and Place pauses `T#1s` after closing the gripper so the jaws finish before the lift. The HMI shows elapsed / remaining while the timer runs.

### Output Processor
Writes a digital output or a PWM channel. Digital 0 is the gripper in the factory programs.

```
DIG <index> <value>
PWM <index> <value>
```

| Token | Meaning |
| --- | --- |
| `DIG n v` | Digital output *n* (0-15). `v > 0` is TRUE, `v = 0` is FALSE |
| `PWM n v` | PWM output *n* (0-15). *v* is written as a BYTE (0-255) |

```
DIG 0 1.0
DIG 0 0.0
PWM 1 30
```

In Pick and Place Euler Angle Tool and Vision Pick and Place, `DIG 0 1.0` opens the gripper and `DIG 0 0.0` closes it (same mapping as CNC `M300` / `M400`). The output stays at the last value until another Output (or Logic `OUTPUT`, or CNC M-code) changes it.