##  This is the main GUI class.
All the painting methods take place here.

After updating the graph from json file throu the JSON_UPDATES class,

it draws all the aspects of the game: Robots, fruits, canvas, edges and nodes.


It also shows the current time, score and details of the game.

* Throughout the game you can use the buttons to get certain information:

1.How much games we played in the server :

extract from the database the amount of games that you played on this server.

2.Our max game:

display the max game that you can play at the moment.

3.Our higher score for each level:

display your record for each level in a table.

4.Our rank for each level:

display the position of your record relatively to others.

### Parameters:

private DGraph d.

double EPSILON = 0.0005.

private game_service game.

private Graph_Algo gra.

private graph g.

private static double minX=0, maxX=0, minY=0, maxY=0.

private static int scoreInt.

private String[] RobotsImg.

private String[] FruitImg.

private String[] GameImg.




### constructors:

MyGameGUI - Default constructor, connects all the graphs(Graph_Algo and DGraph) to the StdDraw class.

MyGameGUI(graph g) - A constructor that gets a graph as an argument and setting all the inner graphs by him.

### Functions:

init(graph gr) - Initialize the Graph_GUI from given graph.

initFromJson(Json_Updates ju) -  Initialize this GUI from a [Json_update](https://github.com/Avital-Pikovsky/The-Maze-of-Waze/wiki/_new) object, mirroring this graph from the game server.

drawFirstGraph(Json_Updates ju) - The main paint function, drawing the whole graph, with edges, nodes and fruits.

drawCanvas - This method paints the canvas, the size of the canvas is dynamic, as it always fit the nodes location.

drawNodes - This method paint all the nodes of the graph, with their key.

drawEdges - This method paints all the edges of the graph, with their weights.

reDrawGraph(Json_Updates ju) - The main reDraw method, updating all the aspects of the game on the gui.

reDrawFruits - Method that is used to update the fruits situation on the graph during the game.

reDrawRobots - Method that is used to update the robots situation on the graph during the game.

void printOnCanvas() -Prints the current left time and score during the game.
	 
gui - The main GAME method, asks the player which game mode a game level he wants to play, setting the graph by his choice, and calls the Manual\Auto game methods.

playManual(Json_Updates ju) - This method gives the player the ability to play manually, place the robots and moving them as he wish.

playAuto(Json_Updates ju) - This method allows the player to see the game played automatically.


synchronized void ThreadMove() - This Thread will move the robots on the graph with a dynamic sleep time,
 that will be decided by the distance between the robot and his closest fruit.
 


### Getters&Setters:

getGraph&setGraph(graph g)

getDgraph&setDgraph(graph g)

getGame&setGame(game_service game)

getAlgo&setAlgo(Graph_Algo ga)

![2](https://user-images.githubusercontent.com/57085913/72685777-0f394a00-3af6-11ea-9325-9a5c6548970c.jpeg)
![1](https://user-images.githubusercontent.com/57085913/72685787-1d876600-3af6-11ea-85fb-4f88e0eb4b90.jpeg)
![4](https://user-images.githubusercontent.com/57085913/72685791-29732800-3af6-11ea-9254-2ec994b7d8b3.jpeg)