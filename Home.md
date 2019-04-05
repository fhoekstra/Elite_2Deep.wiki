![](https://imgur.com/M1p0Mgd.jpg)

Welcome to the Elite_2Deep wiki!
# Elite_2Deep

## I am not a (Python) programmer
Then just download the game as a .exe from: https://drive.google.com/open?id=1-otbNO_9UiUVNWo3MMV3O0IBOv1tRNwx
It has been tested on Windows 10 and Windows 7, and probably does not work on Mac, Linux or other OS.

## Setup
Install Python 3.6.
Use pip to install the modules pygame and numpy.
There is also a requirements.txt with the pip freeze, which might work if you want to use that (not tested).
The game has been tested on Windows 7 and 10, but should also work on other operating systems.

In the repo directory, run "python Elite2Deep.py" to run the game.

## Gameplay
This is a local multiplayer game.
The controls are in controls.py
The default weapon configuration is a laser for primary fire (watch the heat!) 
and a railgun for secondary fire (5 bullets in a clip, then reload. 45 bullets total)
The movement is almost Newtonian, except that there is a maximum translational and a maximum rotational velocity.
This means aiming is difficult.

## Customisability for artists
Shipshapes are in shipshapes.py
You can add your own. The format is a list of coordinates [(x1,y1), (x2,y2), ...]
Which ship shapes are loaded into the game is determined in Elite2Deep.py Ctrl-F for the ship names and replace them with your custom shapes' names.
