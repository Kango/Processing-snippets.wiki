simple way to make a triangle inside a circle 

//
// ---------------------------------------------------------------
//
void setup()
{
  // init
  size(800, 600);
  noFill();
} // func 
//
//
void draw() 
{
  // runs on and on  
  background(255);
  //
  final int x1 = 300;  // pos 
  final int y1 = 300;
  final int diameter  = 100; // diameter circle
  final int radius = diameter / 2;  

  //
  stroke(255, 2, 244);
  ellipse (x1, y1, diameter, diameter);
  //
  stroke(255, 2, 2);
  triangle ( 
  x1-radius, y1, // left point 
  x1, y1-radius, // upper point
  x1+radius, y1 );  // right point
  //
} // func 
//

// =====================================================================


