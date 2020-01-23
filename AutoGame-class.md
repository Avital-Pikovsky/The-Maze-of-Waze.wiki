## This class represent the auto game mode.

It contains algorithms that suppose to maximize the score on each stage of the game.

It places the robots on the best starters positions, near the fruits,
and move them on the graph towards the next fruits.

### Parameters:

private MyGameGUI my.

double EPSILON = 0.00000001.

private game_service game.

private DGraph d.




### Constructors:

AutoGame() - Default constructor, create new AutoGame with empty parameters.

AutoGame(MyGameGUI my) - Constructor that gets MyGameGUI and set the parameters by it.

### Functions:

allFruitToEdges(ListFruit list) -  This method set a source and destination for a list of fruits.

FruitToEdge(Fruit f) - This method gets a fruit as an arguments, looping on the graph edges, and with math formula decides on which edge that fruit exist.

addAutoRobot - Method that locates each robot near a fruit before the start of the game.

AutoNextNode(ListRobot list) - Method that decides each robot next move throughout the game.
The purpose of this method is to eat as many fruits in the most efficient way, calculating the shortest paths and considering the other robots in the way.

private Fruit closestFruit(Robot r, ListFruit list) -  This method gets a robot and a list of fruit,
and decides for the robot the best fruit to go after, and removes this fruit from the list.

private List<Fruit> leftZone(ListFruit list) - This method gets a list of the graph fruits,
creating a new list of fruits that will contain only the fruits that positioned on the left side of the graph.

private List<Fruit> rightZone(ListFruit list) - This method gets a list of the graph fruits,
creating a new list of fruits that will contain only the fruits that positioned on the right side of the graph.

### Getters&Setters:

getGUI&setGui(MyGameGUI g)

getGame&setGame(game_service game)

getD&setD(DGraph d)