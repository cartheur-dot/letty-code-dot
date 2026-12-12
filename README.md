# letty-code-dot

`dot-code` (also referred to as `L-CODE`) is a compact interpreted language for programming dot, letty, and other personal robots. It is designed for expressive behavior scripts built from sensor data, variables, control flow, and built-in actions.

## About the language

Programs can coordinate actions such as movement, head tracking, sounds, and lights with only a few lines of code. The language includes variables, conditional and loop constructs, subroutines, and a small stack for simple calculations. It is intended for robot behavior rather than computation-heavy workloads.

Deploy a program alongside the `L-CODE` runtime files on a compatible dot programming memory wafer, then transfer it to the robot over Bluetooth. This language underpins robotic product work including [letty](https://github.com/Emotional-Toys/animals-letty) and [dot](https://github.com/cartheur-dot/dot-os).

## Repository contents

This repository currently contains the language reference and example behavior scripts. The product-specific interpreter is described in [baseline/README.md](baseline/README.md); it is not included here.

Read the complete [dot-code reference guide](reference/Reference.md). The guide documents version 0.1 and notes where a feature requires a later runtime.

### An example behavior

```
:Main
        PLAY:ACTION:STAND
        WAIT
        PRINT:"CENTER HEAD"
        PLAY:ACTION:MOVE_HEAD:0:0
        WAIT
        PRINT:"MOVE HEAD AROUND UNTIL BALL IS SEEN"
        PLAY:ACTION:SEARCH.HEAD.LOWCENT:PINK_BALL
        WAIT

:StartTracking
        PRINT:"SEE THE BALL, START TRACKING IT"
        PLAY:ACTION:TRACK_HEAD:PINK_BALL

:CheckBall
        IF:Pink_Ball:=:1:THEN
               PRINT:"GOOD, PINK BALL STILL IN SIGHT"
               GO:BallDir
        ELSE
               PRINT:"LOST IT, JUST WAIT UNTIL TRACK COMMAND TIMES OUT"
               WAIT
               PRINT:"NOW START OVER"
               GO:Main       
        ENDIF

:BallDir
        PRINT:"SEE IF THE BALL IS WAY OFF ON LETTY'S SIDE"
        WAIT:1
        // CHECK ONE SIDE
        IF:Head_Pan:>:35:THEN
               IF:Wait:=:1:THEN
                      PRINT:"IT IS SO TURN IN THAT DIRECTION"
                      PLAY:ACTION:TURN:Head_Pan
                      GO:HoldASec
               ENDIF
        ENDIF
        // NOW THE OTHER SIDE 
        IF:Head_Pan:<:-35:THEN
               IF:Wait:=:1:THEN
                      PRINT:"IT IS SO TURN IN THAT DIRECTION"
                      PLAY:ACTION:TURN:Head_Pan
                      GO:HoldASec
               ENDIF
        ENDIF

        // BALL MUST BE SOMEWHAT IN FRONT OF LETTY
        IF:Head_Tilt:>:-60:THEN
               IF:Wait:=:1:THEN
                      PRINT:"WALK FOREWORD A BIT, ADJUST DIR SLIGHTLY"
                      PLAY:ACTION:WALK:Head_Pan:30
                      GO:HoldASec
               ENDIF
        ENDIF
        GO:KickIt

:HoldASec
        WAIT:10
        IF:Wait:<>:1:THEN
               GO:HoldASec
        ELSE
               PRINT:"NOW RE-ORIENT LETTY VS. BALL"
               GO:BallDir
        ENDIF

:KickIt
        PRINT:"SAVE SNAPSHOT OF HEAD PAN VALUE BEFORE WE MOVE"
        SET:pan:Head_Pan
        WAIT:500
        IF:Head_Pan:=:pan:THEN
               PRINT:"STOP TRACKING"
               STOP
               PRINT:"KICK AT THE BALL"
               PLAY:ACTION:KICK:pan:1000
               WAIT
               WAIT
               PRINT:"START FROM THE BEGINNING"
               GO:Main
        ELSE
               GO:CheckBall
        ENDIF
```
