## Weights assigned to the prioritized objectives
|Objectives|Weightage|
|----------|---------|
|Performance|8|
|Safety|6|
|Detachable|5|
|Design|4|
|Compact|4|

## Pugh chart
| |Weightage|Design 1|Design 2|Design 3|Design 4|
|-|---------|--------|--------|--------|--------|
|Performance|8|-|0|D|-|
|Safety|6|0|+|D|++|
|Detachable|5|--|0|D|+|
|Design|4|++|0|D|-|
|Compact|0|-|+|D|+|
|+ score||8|6|0|15| 
|- score||18|8|0|20|
|Total||-10|-2|0|-5|

The best concept selected is ** Design Idea 3 **

### Justification of Pugh chart
|Design idea|Objective|Score|Justification|
|-----------|---------|-----|-------------|
||Performance|-10|This design playing chords involves some friction which may damage the strings|
||Safety|0|Chords are made of rubber therefore no issue of safety|
|1|Detachable|-10|This design has to be fixed to the guitar and to remove the machine from the guitar is tough|
||Design|8|Number of actuators required is less|
||Compact|0|Setup takes a lot of space as more comnponents are involved|
|-----------|---------|-----|-------------|
||Performance|-8|As one motor plays 2 strings at a time quality of music is less|
||Safety|6|The number of motor involved are less hence it does not consume lot of energy  and less heating takes place|
|2|Detachable|0|Only single part is mounted|
||Design|0||
||Compact|0||
|-----------|---------|-----|-------------|
||Performance|-16|Single motor has to traverse first to last string many tunes cannot be played|
||Safety|6|There is no contact betweeen any components|
|4|Detachable|5|No part is fixed directly to the guitar as the motor and some components are mounted on seperate stand |
||Design|-4|Chord construction involves solenoid|
||Compact|4|Components involved are less and all the components used are mounted on single base|

### Selected Design
## 6.List of subsystems:
    i. U
    
## 8.System interaction details table(for all the subsystems)
 
  _Interaction details:_
  

  **Material interactions**: Solids, Liquids and gases that flow from one subsystem to next.
  
  **Energy interactions**: Energies that must be transmitted or shielded between subsystems.

  **Data interactions**: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to the next.

  **Spatial interactions**: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems. 
   
                     User Input
  
|Interactions|Notification |Play Music |
|------------|-------------|------------|
|Energy interaction|Yes|Yes|
|Data interaction|Yes|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|


There is a energy interaction between user input and notification since there is a transmission of power.The given input is taken as a data and the output is given in the form of display.To play the music electrical energy is converted into sound energy.The given data is taken as the input to play the selected music.There is no material interaction between the user input and to play the music.All the sub systems are spatially interconnected.



 Play Music
 
|Interactions|User Input |Notification |
|------------|-----------|-------------|
|Energy interaction|No|Yes|
|Data interaction|Yes|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|


To notify user at the end of each music by displaying music energy interaction is required. To play next music and maintain equilizer data interaction is required.All the sub systems are spatially interconnected.

