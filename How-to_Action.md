#### --Before creating an extension, please make sure to read the description of this extension point on the home page of this wiki.--  

First, on the dependencies view, add our component as a necessary plug-in like in figure 1. Also add the swt library.

![figure 1](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_7.png)  

To create a new action, first create an extension to our extension point like in figure 2.

![figure 2](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_9.png) 

The class is the class that implements the interface necessary to create an action (MUST implement all the function of the interface).  

Now all is left is to do is to develop the class. The getActionName method has the action's name, it returns that name, which is named from the user. The execute method receives a PackageInfo list, which contains information of the package(s). This way the action can be developed based on that information.

On the documentation of each method, there is an explanation of what is supposed to return.
