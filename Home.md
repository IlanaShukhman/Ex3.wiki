# The maze of waze

In this project, we have robots and fruits on a graph. Our objective is to collect as many fruits as possible in a limited time.

## gameClient

In this package, we have Fruit and Robot classes, GameServer, MyGameGUI, SimpleGameClient, and KML_Logger.

### Robot

This class represents a Robot on a graph. It has an id, a position on the graph, value, speed, and a fruit target. It also has a source node and a destination node. It is a simple class with getters and setters, and init from Json option.

### Fruit

This class represent a fruit, which has a location, a value, a type and the edge it is on. If the fruit type is -1, it will be a banana, and if it is 1, it will be an apple. This is a simple class and has getters and setters, and init from Json. 

### GameServer

This class represent the same Game Server information that give us the server.
In this class we are simply parsing information from the server in Json format and build a Robot object
This class have the same variables and methods such as:
Constructors, Getters, Setters, init from Json, toString.



### KML_Logger

The purpose of this class is to make a KML file of a running game. It will run alongside with the game, and save the robots and fruits' coordinates every second. The method to create the file will be called when the constructor is used. 

### MyGameGUI

This class draws the graph, robots and fruits, and allow us to see the robots' movements.

First, the user will be able to choose the level he wants, and then if they want to manually move the robots or not. If the user chose manual, you will have to click first on the robot you want to move, and then click on the node you want it to move to.

It diplays the current level, the time left to the end, and the score. 

There is an empty constructor, and one that gets Dgraph, list of robots, and a list of fruits. This class has getters and setters, and a draw function. For the drawings, we use the StdDraw library, so the running time is slower than graphics.

### SimpleClientServer

The purpose of this class is to play a game. On a road map, you will see robots and fruits. You can choose to move the robots manually, or let them move automatically. The winner is the one to eat the most fruits!

### Data 

This package contains the kml files, the maps used for the graph, and a table with the best scores we got.

## algorithms, dataStructure, utils

To learn more about these packages: https://github.com/MikePeri/Graph/wiki

