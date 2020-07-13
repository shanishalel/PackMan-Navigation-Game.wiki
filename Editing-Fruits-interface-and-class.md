This interface represent a fruit struct, the fruit is update to the server every time the robot eat him and will change his location in the graph.
     
Every fruit composed by :    
* graph - graph that represent the graph of the scenario of the game.
* edge_data - that represent the edge that the fruit on here.  
* int type - that represent the type of the fruit (-1 is for low to high, 1 is from high to low). Notice: in our game the fruit type are girl or boy . 
* int value - that represent the value that the fruit equals to. 
* Point 3D - that represent the point on the graph were the fruit is located.
* int src - that represent the src of the edge that the fruit is located on.  
* int dest - that represent the dest of the edge that the fruit is located on.
* boolean visited - that represent if the fruit is on the path of one of the robots or no.
  
Main function:
* ' init '- This function init a fruit from the string s by reading from the json. the function reading from the json and init it to fruit struct to the correct field.
* ' findFruitPlace ' - This function gets graph and fruit and set the dest, src and edge the function pass all the nodes and check for every node if the dest between the 2 nodes is equals to the dest between the first node to the fruit and form the fruit to the next node. if it does she will set the edge of the fruit to be the edge btween them also the src and dest.