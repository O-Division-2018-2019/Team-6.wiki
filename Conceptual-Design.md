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

1. Indication while shifting from one song to another
1. Beats are played as coded
1. Robot should be remote controlled


|User action|System behaviour|
|-----------|----------------|
|On the robot||
||Start the music|

1. Indication while shifting from one song to another

|User action|System behaviour|
|-----------|----------------|
||Start the music|

2. Beats must be played as coded

|User action|System behaviour|
|-----------|----------------|
|Input the beat notations||
||Accept the code|
||Play the music|

3. Robot should be remote controlled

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


#### Conceptual Design 1

![IMG-20190503-WA0028](https://user-images.githubusercontent.com/47131063/57344921-b17ef080-7166-11e9-8e13-00b6ff87b2a5.jpg)

#### Conceptual Design 2

![IMG-20190503-WA0026](https://user-images.githubusercontent.com/47131063/57344982-ef7c1480-7166-11e9-9967-c6117e61b7bd.jpg)

#### Conceptual Design 3

![IMG-20190508-WA0009](https://user-images.githubusercontent.com/47131063/57345044-22260d00-7167-11e9-9446-02feefd12cae.jpg)


#### Conceptual Design 4

![IMG-20190503-WA0024](https://user-images.githubusercontent.com/47131063/57346934-299ce480-716e-11e9-9718-6b07e5acf581.jpg)


