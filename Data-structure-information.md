In this project we made few main class each one represent other struct or having other goal. 
The main class:  
  
 * Fruits (Interface) - this interface in his implements represents the hitchhiker in our game. 
The fruit struct composed from : graph, edge_data, int type, int value, point 3D, int dest, int src.   
The main functions in fruits interface are :       
1. 'init'- init from a json file the fruits .  
2. 'findfruitplace' - gets graph and fruit and set the dest src and edge .  
  
For more information on the struct fruit go to section 'code' .
  
* Robots (Interface) - this interface represent a robot structure in our game it's the car struct. The robot struct composed from: int value, int id. int src, int dest, int speed, point 3D .   
The main functions in the robots inteface are :   
1. 'init' - init from a json file the robots.  
2. 'IsDone' - boolean that mark if the robot gets to his destination .  
  
For more information on the struct robot go to section 'code' .  
  
* ThreadGame - this class include all the Threads in the game .   
   
* KML_Logger - this class made the transition for KML file so we will able to see the game in 'Google Earth' .  
  
* MyGameGui - this class will draw the game , this class is using the StdDrawGame library to draw the game.     

* Automatic- this class include all the function that help as build the automatic game.

* Manual- this class include all the function that help as build the manual game.   
 
### for more information please go to the match section to the right. 


  


