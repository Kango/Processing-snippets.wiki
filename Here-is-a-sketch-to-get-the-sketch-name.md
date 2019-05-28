

**Remark about the sketch name**

Avoid having a sketch name that is equal to a class name in the sketch 

**Here is a sketch to get the sketch name**

     
     String sketchName1;
     
     void setup() {
       size(600, 600);
       background(0); 
     
       sketchName1 = this.getClass().getSimpleName();
     
       println(sketchName1);
     }
     
     void draw() {
       //
       background(0);
       text(sketchName1, 30, 30);
     }
     //
     
