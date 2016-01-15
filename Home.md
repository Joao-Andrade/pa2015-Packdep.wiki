#Packdep - Package dependencies

This component has the objective to show the dependencies between the packages of the work-space. This is a graphical component, so it creates a view where the packages are represented by nodes with the name of the package and if the package depends on another package, it will show an arrow from the package to the package it depends. The figure 1 shows this representation.  
![figure 1](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_1.png)  
In figure 1 it is possible to see that package 3 dependes on package 2 and package 2 depends on package 1.  

##Extension points  

###Packdep Style  
This extension point allows to customize the way this component represents the packages.  
It is possible to create many styles but only one is shown at any given time. But don't worry, it is possible to change between the styles by clicking on the icon on the top right corner of the view as shown in figure 2.  

![figure 2](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_2.png)  

By clicking on the icon, it shows a list with the names of all the styles available and clicking on one of them activates that style.  
Figure 3 and 4 shows a couple of styles.  

![figure 3](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_3.png)  
![figure 4](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_4.png)  

It is possible to change the following parameters for each package:  
* **Color** - color of the package
* **TextColor** - color of the name of the package
* **HighlightColor** - color of the package when highlighted
* **BorderColor** - border color of the nodes (packages)
* **BorderHighlightColor** - border color when highlighted
* **Size** - node (package) size
* **TextFont** - text font of the name of the package
* **BackgroundColor** - view's background color
* **Icon** - icon shown on the node (package)

When creating an extension the following parameters will be given to help create a richer style:  
* **Global parameters** - parameters that concerns the workspace:
    * **numberOfPackages** - number of packages on the workspace
    * **numberOfDependencies** - number of dependencies on the workspace
    * **numberOfClasses** - number of classes on the workspace
* **Package parameters** - parameters that concern each package:
    * **packageElement** - Package element
    * **name** - name of the package
    * **numberOfClasses** - number of classes inside the package
    * **numberOfLines** - number of lines inside the package
    * **numberOfDependencies** - number of dependencies of the package
    * **dependencies** - package elements that this package depends on

This allows to have multiple styles to analyse different aspects of the package and the workspace. For example, it is possible to have a style based on the number of classes each package has and check which has more classes or if there is a package with no classes at all, and another style to check if there are packages with more than a number of dependencies or if there are packages with many code lines or a few code lines.  

For a tutorial how to implement an extension for this extension point check the [How-to Style] (./How-to_Style) section of this wiki.

###Packdep Action

This extension point allows the component to perform any action (eg:underline something in the graph).

Figure 5 shows how the interaction happens, by clicking on a package (node), it opens a pop-up menu, where the Actions will appear, if there's any action coded.

![figure 5](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_5.jpg)

To perform an action, it's mandatory that two parameters are filled up, extending the interface of the ActionPoint:
* **String getActionName** - Name of the action
* **execute(List<PackageInfo> selectedPackages)** - What the action will really do; The parameter is a list of PackageInfo (will explain better later), and this list contains the packages that are selected.

Figure 6 shows four diferent packages selected, so the action will be perform for the all four packages.

![figure 6](https://raw.github.com/Joao-Andrade/pa2015-Packdep/master/wiki_images/figure_6.jpg)

When creating an extension the following parameters will be given to help create an action:
* **Package parameters** - parameters that concern each package:
    * **packageElement** - Package element
    * **name** - name of the package
    * **numberOfClasses** - number of classes inside the package
    * **numberOfLines** - number of lines inside the package
    * **numberOfDependencies** - number of dependencies of the package
    * **dependencies** - package elements that this package depends on

This allows to have multiple action to analyse different aspects of the package.

For a tutorial how to implement an extension for this extension point check the [How to Action] (./How-to_Action) section of this wiki.

##Extensions 

###Classdiagram Action 

It's an extension from the actionPoint, ClassDiagram.Action. His function is when the user highlight a class/interface diagram it will highlight the package that contains that class. This only works if there's something highlighted, or it will just show a message on the console that nothing is highlighted.

###Deepsearch event 

This is actually provided as a service and not as an extension point. What our component do with this service is when a user searches for something, if there is a package that contains or is what the user searched for, the package becomes highlighted on our view. This only works if the user leaves the "search for" and "search in" empty or selects the package option. If chooses to "search for" or "search in" for something else, nothing is highlighted. 