## This class represents the manual game mode.
It allows the player to choose the start locations of the of the robots, and to move them around on the graph, eating them and follow his score throughout the game.


### Parameters:

private static int robPoint = 0.

private DGraph d.

double EPSILON = 0.0005.

private game_service game.

private String[] RobotsImg.

### Constructor:


ManualGame(MyGameGUI my) - A constructor that gets MyGameGUI object as an argument and set the parameters bt it.

### Functions:

addManualRobots -  Method thats allow the player to locate the robots before the game starts, by clicking on the screen.

chooseRobot - Method to allow the player to control a specific robot, using the keyboard.

checkIfNext(int src) - This method checks if the player clicked on a valid node, a valid node is a node that is a neighbor of the current node.

