## Functionality of DRILL BIT DISPENSER
|SI.no|INPUT|DISPENSING INPUT|STORAGE|
|----|----|----|----|
|1.|Scanning I.d|Movement of drill bits|Record of student information|
|2.|availability of drill bits|dispensing channel opening mechanism|access to student information|
| | |closing mechanism| |
|3.|accessing drill bits|updating amount of drill bits|indication when all bits are not present|

## MORPHOLOGICAL CHART
|SI.NO|INPUT|DISPENSING INPUT|STORAGE|
|----|----|----|----|
|1.|Scanning student information|1.Movement of drill bits|1.Record of student information|
|a|barcode reader|30 rpm motor| |
|b|IR sensor|60 rpm motor|
|c|RFID sensor|stepper motor| |
|2.|Availibility of drill bits|2.Dispensing channel mechanism|2.Access to student information|
|a|weight sensor|pop-up mechanism|digitally|
|b|IR sesnor|slide mechanism|through manual input|
|c|touch screen|drop mechanism| |
|3.|Storage of drill bits|3.Closing mechanism| |
|a|chain belt|drop and shut mechanism| |
|b|stand|slide and stop mechanism| |
|c|conveyor belt|pop and stop mechanism| |
|4.|Accessing drill bits|4.Updating amount of drill bits|4.Indication that all drill bits are present|
|a|Through cubical container| |beeping alarm|
|b|pop-up mechanism| |beeping lights|
|c|drill bit rock/stand| |digital record|

## CONCEPT SELECTION

### WEIGHTAGE TO OBJECTIVE
SI NO|OBJECTIVE|WEIGHTAGE|
|----|----|----|
|1|SAFETY|8|
|2|EASE OF USE|7|
|3|PORTABILITY|3|
|4|PRECISION|5|
|5|COST|8|

## PUGH CHART
|OBJECTIVE|WEIGHTAGE|CONCEPT 1|CONCEPT 2|CONCEPT 3|CONCEPT 4|
|----|---|----|----|----|---|
|SAFETY|8|-|++|DATUM|-|
|EASE OF USE|7|+|+|DATUM|+|
|PORTABILITY|3|-|--|DATUM|-|
|PRECISION|5|-|++|DATUM|+|
|COST|8|-|+|DATUM|-|
|+ SCORE| |7|41| |12|
|- SCORE| |-22|-6| |-19|
|TOTAL| |-15|35| |-7|

THE BEST CONCEPT SELECTED IS CONCEPT 2.

## JUSTIFICATION
|CONCEPTS|OBJECTIVE|SCORES GIVEN|JUSTIFICATION|
|----|----|----|---|
|CONCEPT 1| | | |
| |SAFETY|-8|AS THE RACK IS SUPPORTED BY TWO CORNERS THERE ARE HIGH CHANCES OF MACHINE BREAKING DOWN.|
| |EASE OF USE|7|CHAIN BELT USED IN THE MACHINE WILL SIMPLIFY THE WORK.|
| |PORTABILITY|-3|MACHINE IS FIXED/HEAVY.|
| |PRECISION|-5|THE SERVO MOTOR MECHANISM CAN CAUSE SLIPPING OF THE BITS|
| |COST|-8|THE PARTS INVOLVED ARE EXPENSIVE |
|CONCEPT 2| | | |
| |SAFETY|16|THERE IS NO HUMAN INTERACTION WITH THE PHYSICAL MECHANISM NO CHANCES OF WIRE ENTANGLEMENT.|
| |EASE OF USE|7|THE DEPOSIT AND THE WITHDRAW SECTION ARE ACCESSIBLE.|
| |PORTABILITY|-6|LARGE HORIZONTAL SPACE IS BEING USED.|
| |PRECISION|10|DUE TO SLOTTED CONVEYOR BELT AND ABSENCE OF SERVO MOTOR DRILL BIT MOVER MECHANISM |
| |COST|8|DUE TO PRESENCE OF 3 SENSORS |
|CONCEPT 4| | | |
| |SAFETY|-8|AS THE RACK IS SUPPORTED BY TWO CORNERS THERE ARE HIGH CHANCES OF MACHINE BREAKING DOWN.|
| |EASE OF USE|7|THE INPUT PROVISION IS SEAMLESS |
| |PORTABILITY|-3|IT IS VERY HEAVY AND ACQUIRES A LOTS OF SPACE.|
| |PRECISION|5|DUE TO WEIGHT SENSOR RFID COORDINATION, THE ACCOUNTING OF DRILL BITS IS VERY PRECISE.|
| |COST|-8| COMPONENTS USED ARE EXPENSIVE|

## Sub-System Identification
1.Disc handling unit
2.launching unit
3.Interface Unit
4.Chassis

## Establishing Means-Morphological chart
|SI.no|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|----|----|----|---|---|---|
|1.|indication|ultrasonic sensor|IR sensor|photoelectric sensor|PIR sensor|
|2.|machine switch|small Rocker|toggle SPDT|limit switch|push lock switch|
|3.|launcher|rotating arm without track|rotating arm with track|straight belt launcher|Rotating fly wheel launcher|
|4.|process completion|buzzer|LCD screen display|LED indicators|speaker|
|5.|Disc Holders|Mechanical arm|edge clamping|gripper belt|robotic arm|
|6.|Aim(elevation)|hydraulics|screw mechanism|helical gear drives| |
|7.|speed control|potentiometer|PWM motor using arduino| | |
|8.|loading and storage system|hopper and pusher|using servo motor|helical screw mechanism|

