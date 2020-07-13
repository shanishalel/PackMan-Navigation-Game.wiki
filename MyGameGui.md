This class represents the gui graph that we initalize , every MyGameGui have :
* public  graph graph; - graph object
* public Hashtable<Point3D, Fruit> fruits; - hashtable for the fruits
* public Hashtable<Integer, Robot> robots; - hashtable for the robots
* public LinkedList<Point3D> points = new LinkedList<Point3D>(); - linked list of points
* public double X_min = Integer.MAX_VALUE; - the x min value in the frame
* public double X_max = Integer.MIN_VALUE; - the x max value in the frame
* public double Y_min = Integer.MAX_VALUE; - the y min value in the frame
* public double Y_max = Integer.MIN_VALUE; - the y max value in the frame
* game_service game - object of game_service 
* public KML_Logger KML - object of kml logger that we will able to create kml logger


### The main function in MyGameGui are: 
* Playautomatic()- This function is playing the automatic game by open a object of  Automatic (this class include all the algoritms for automatic game) and set her this (my game gui).All the algorithm that we used is detailed in the Automatic section.
* setXY(double x , double y)- This function get the point that the user clicked on it the frame from the StdDraw lib that we made (g_StdDraw ).
* PlayManual()- This function is playing the manual game by open a object of Manual (this class include all the algoritms for manual  game) and set her this (my game gui).All the algorithms that we used is detailed in the Manual section.  
* Results()- This function is meant to show the results of the id that the user entered, in this function we connect the server and using sql get the info that we need, we print the user the level he is in it, the best score in all levels, numbers of game he play in the sever and his place according to the team play in the server.
	
### For the results :
![WhatsApp Image 2020-01-22 at 15 21 39](https://user-images.githubusercontent.com/57361588/72902619-793f3280-3d34-11ea-9f5c-a9682136317e.jpeg) 
![WhatsApp Image 2020-01-22 at 15 21 40](https://user-images.githubusercontent.com/57361588/72902608-75131500-3d34-11ea-9eb9-2522b98e2a0d.jpeg)
![WhatsApp Image 2020-01-22 at 15 21 40 (1)](https://user-images.githubusercontent.com/57361588/72902616-77756f00-3d34-11ea-9b9e-c9714d2b4493.jpeg)
