#Packdep - Package dependencies

This component has the objective to show the dependencies between the packages of the work-space. This is a graphical component, so it creates a view where the packages are represented by nodes with the name of the package and if the package depends on another package, it will show an arrow from the package to the package it depends. The figure 1 shows this representation.  

![figure 1](../../wiki_images/figure_1.png)  

In figure 1 it is possible to se that package 3 dependes on package 2 and package 2 depends on package 1.  

##Extension points  

###Packdep Style  
This extension point allows to customize the way this component represents the packages.  
It is possible to create many styles but only one is shown at any given time. But don't worry, it is possible to change between the styles by clicking on the icon on the top right corner of the view as shown in figure 2.  

![figure 2](../../wiki_images/figure_2.png)  

By clicking on the icon, it shows a list with the names of all the styles available and clicking on one of them activates that style.  
Figure 3 and 4 shows a couple of styles.  

![figure 3](../../wiki_images/figure_3.png)  
![figure 4](../../wiki_images/figure_4.png)  

It is possible to change the following parameters:  
-a
-b
-c
-d

###Packdep Action

(descição desta extensão e link para a pagina do wiki com o how to para implementar esta extensão).

