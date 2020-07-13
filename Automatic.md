This class include all the algorithms for the automatic game , we used one field in this class MyGameGUI the field is MyGameGUI. the object MyGameGUI will let as use all the funcion and field that we create in the MyGameGUI. 

### This class include the function : 
* constructor 
* Playautomatic(game_service game, int serv )- This function get the game and num of sceneario,
 the function locate the robots by run on the fruit list (reading it from the json) and check 
 for every fruit what is the closest node and then locate the robot on this node. the function 
 called helper function startGameNow.
* startGameNow(game_service game ,graph gg , int sen)- This function get the game, graph , num of scenario and start the game, start the kml file and all our threads. while the game is running the function call help function - the smartmove.  
* smartMove(game_service game, graph gg)- This function is the automatic play moves that we create, this function goal is to create the ultimate path for all the robots in the game that we will get the best score and win the game ! this function idea is checking for every robot which fruit is the closest to him by using the shortestpathdist (graph_algo) and save the min path by list of nodes, then she will determined the path for the node by the helper function SetPath, and move the robots by the helper function MoveRobot. then she will call the reRobot, reFruit function and gameGui.paint() function. 
* private List<node_data> SetPath (game_service game, MYdataStructure.graph gg, Robot ro, Graph_Algo graphA)- This function set the path for the robot by pass all the fruit and check which fruit in the closest fruit by the shortestpathdist (graph_algo) after this the function will set the closest fruit as visited so the other robots won't go there. 
* MoveRobot(game_service game, MYdataStructure.graph gg, Robot ro, Graph_Algo graphA, List<node_data> ListGr)- This function is moving the robot to the location of the closest fruit by the list of node she gets. 
* reRobot(game_service game, MYdataStructure.graph gg)- This fucntion is refresh the robot list she gets from the server . 
* reFruit(game_service game, MYdataStructure.graph gg)-  This fucntion is refresh the fruit list to the most recent fruit she will get from the server. 
