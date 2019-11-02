# Welcome to the Javascript-mutable-data-and-prototypes- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-storing-private-data-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-different-use-of-OR-/wiki)
***

Javascripts [_**prototype**_](https://github.com/Incrementis/Javascript-prototype-and-instance-/wiki) has its [benefit](https://github.com/Incrementis/Javascript-methods-on-prototypes-/wiki)s, but the use of [mutable](https://developer.mozilla.org/en-US/docs/Glossary/Mutable) data within _**prototype**_ should be done with caution.  

There exists also immutable(unchangeable) data.

🔖 The difference, very simply put, seems to lies in memory allocation.

Here follows a purely made up example of an immutable variable:

```javascript
// Variable x has the memory ID 42 
var x = 5; 

// Variable x changed its memory ID to 666
x = 4;
```
🔖 Interpreting the listing above, a mutable vaiable would have a fixed memory ID while an immutable has not.

Here follows an purely made up example of a mutable variable:
```javascript
// Array x has the memory ID 42 
var x = [33,44]; 

// Array x still has memory ID 42
x.push(55);
```

**Citate:**
"...Mutable is a type of variable that can be changed. In JavaScript, only objects and arrays are mutable, not [primitive](https://github.com/Incrementis/Javascript-object-and-primitive-strings-/wiki) values..."<sup>1</sup>


Personal Note :weary:!:
```
I couldn't find a way to check the memory address of a js variable 
and my research lead me to believe that it ain`t easy to do 
```

The reason for the caution of using mutable data in prototype (e.g. defining an array in a prototype) is that the same data will be shared in all instances.

An example follows:  
```javascript
function Machine(type)
{
    this.type = type;
}

Machine.prototype = 
{
    Models: [],
    addModel: function(model)
    {
        this.Models.push(model)
    }
}


myCar       = new Machine("van");
myVaccum    = new Machine("robot");

myCar.addModel("Hot-Wheels t1000");
myVaccum.addModel("R2D2");

// Outputs: ["Hot-Wheels t1000", "R2D2"]
console.log(myCar.Models);

// Outputs: ["Hot-Wheels t1000", "R2D2"]
console.log(myVaccum.Models);
```
Writing _**addModel**_ in _**prototype**_ will result in storing all models in one array, which is here not desired.
The desired output would be:

```javascript
// Outputs: ["Hot-Wheels t1000"]
console.log(myCar.Models);

// Outputs: ["R2D2"]
console.log(myVaccum.Models);
```
This could be achieved by declaring the array _**Models**_ directly in the class/function _**Machine**_, like the variable _**this.type**_, instead of declaring it in _**prototype**_.

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-mutable-data-and-prototypes-/blob/master/wiki_images/Figure1.gif)

* The black boxes represent states.
* The black spiral arrows represent transition.
* If a black arrow is left clicked then the next state would be reached or an error message would be shown.
* The error would only pop up if a state could not be reached from the current state. 
* "_Interface_" area would show the clicked transition if a state was successfully reached.

To use the project just download the files and execute "**index.html**". Note that all files(folders "**wiki_images**" and "**PaintNET**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

The "**PaintNet**" folder contains **.pdn** files which can be opened and altered with [PaintNET](https://paint-net.en.softonic.com/) for simple picture editing.