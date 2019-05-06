I was thinking about complexity.

The single command like „if“ or „for“ is not complex.

Just read the reference and play with the examples:

https://www.processing.org/reference/

What makes it complex though is the sheer number of lines and the size of the sketch.

There are different parts in the sketch that interact with each other. 

Think of a sketch like of a factory. Let's say a factory that produces cars. One area makes the tires, one the doors, the wind shields, then the car is assembled and so forth. But each area also has multiple sub areas and steps. 

So a sketch is about modularization. That makes code more readable and understandable and maintainable. One step towards modularization is the usage of functions. Also the usage of switch(state) is a step towards modularization: each case-break-clause inside the `switch() {}` is one module.  

The approach of using states is also a powerful approach to tackle bigger problems. A state tells you always what to do; e.g. present a start screen, show a rect with a random color, show a red rectangle, show a score screen...

Then turn to OOP and objects and also use multiple tabs. 
Make sure your setup and draw are reasonably short and split long functions into smaller ones. 

So basically follow what the sketch is doing step by step, take pen and paper if your like and follow in which state we are and what values the variables currently have. The function draw runs approx. 60 times per second so each line is executed very often, but because of the state system always the correct lines. 

It's a matter of practice really.

https://www.processing.org/tutorials/anatomy/