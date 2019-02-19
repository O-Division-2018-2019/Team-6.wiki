# Conceptual Design
### List of input and output of the system.
|Inputs|Outputs|
|------|-------|
|Electrical energy|Mechanical energy|
|Beats|Music|
|||

### Black box
![screenshot 51](https://user-images.githubusercontent.com/47130991/52909009-bbe7c780-32a6-11e9-8bff-a87a1b4cf94f.png)


### List of main functions of the system.
1. Splash screen
1. Display screen
1. Indication while shifting from one song to another
1. Beats must be played as instructed
1. Robot should be remote controlled

### User interaction-system behaviour table
1. Splash screen

|User action|System behaviour|
|-----------|----------------|
|On the robot||
||Play : Welcome|
||Start the music|

2. Display screen

|User action|System behaviour|
|-----------|----------------|
||Display the music played|

3. Indication while shifting from one song to another

|User action|System behaviour|
|-----------|----------------|
||Sense the completion of one music|
||Start the music|

4. Beats must be played as instructed

|User action|System behaviour|
|-----------|----------------|
|Input the beat notations||
||Accept the instruction|
||Play the music|

5. Robot should be remote controlled

|User action|System behaviour|
|-----------|----------------|
|Give the signals||
||Accept the signals|
||Work accordingly|

### Functional tree
![screenshot 54](https://user-images.githubusercontent.com/47130991/52948942-f03fae80-33a0-11e9-9505-e28b0001e613.png)


### Glass box
![screenshot 58](https://user-images.githubusercontent.com/47130991/52951359-9bebfd00-33a7-11e9-9c9f-353215a4b3c2.png)

### Morphological chart

|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|------|------|------|------|
|Power on the robot|switch|voice|touch||
|Play:WELCOME|Voice|Display|vibration||
|Indication|LED|Buzzer|Voice message|Display message|
|Accept the music|Remote control|Touch|Bluetooth module|App|
|Play the chords|Rack and pinion|Belt drives|Gear driver|Cam mechanism|
|Play the strings|Gear drives|Crank rocker mechanism|Belt driver||
|Controlling machine|IR module|Bluetooth module|||




