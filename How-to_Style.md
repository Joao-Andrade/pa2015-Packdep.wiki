#### --Before creating an extension, please make sure to read the description of this extension point on the home page of this wiki.--  

First, on the dependencies view, add our component as a necessary plug-in like in figure 1. Also add the swt library.

![figure 1](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_7.png)  

To create a new style, first create an extension to our extension point like in figure 2.

![figure 2](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_8.png)  

The name is the name of the style. It will be used on the selection menu as the identifier of the style. Be careful as multiple styles can have the same name.  
The class is the class that implements the interface necessary to create an awesome style.  

Now all is left is to do is to develop the class. The init method receives the global information and can be stored in variables. The init method is the first to be called, so the information of the work-space can be available on all methods.  
Each method receives information regarding a package. This way the function can be developed based on this information to personalize the way it shows each package individually.  

On the documentation of each method, there is an example of what is supposed to return.

