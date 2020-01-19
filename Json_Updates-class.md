## This class uses Json files to extract details from the game server to our graph and finally to the gui.

### Parameters:

private DGraph d.

private game_service game.

### Constructor:


Json_Updates(MyGameGUI my) - A constructor thats get MyGameGUI object and set the parameters by it.
### Functions:


init(game_service game) - This method initializes a Graph from a game json file, extracting the edges, nodes and the number of robots.

updateRobots - This method extracts the current robots situation from the game json and adding it to the graph.

updateFruits - This method extracts the current fruits situation from the game json and adding it to the graph.

