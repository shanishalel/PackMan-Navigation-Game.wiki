This class include all the algorithms for the manual game , we used one field in this class MyGameGUI the field is MyGameGUI. the object MyGameGUI will let as use all the funcion and field that we create in the MyGameGUI.

### This class include the function : 
* constructor
* reRobot(game_service game, MYdataStructure.graph gg)- This fucntion is refresh the robot list she gets from the server .
* reFruit(game_service game, MYdataStructure.graph gg)- This fucntion is refresh the fruit list to the most recent fruit she will get from the server.
* moveManual(game_service game)- move the robots manually by getting the x, y of the clicking in the screen from the function setXY, then she will check which robot is the one that the user click on by check if the distance between the x and y is equals to distance from x to p and from p to y . p= click point.
* PlayManual(game_service game, int serv)- This function is playing the manual game by paint all the fruit by getting it from server and repaint it . 
