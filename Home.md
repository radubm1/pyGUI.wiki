Welcome to the pyGUI wiki!

I designed an interface that allows loading open source Python scientific libraries, thus facilitating access to a plethora of tools to create mathematical models and interpret data for specific domains such as business, economic or social sciences. 

For this particular application, I have used the v2.7 of Python, GTK+ v2.0, v.3.8 of Glade, v.3.8.1 of Eclipse.

![Interface](https://github.com/radubm1/pyGUI/blob/master/myproj/radum/pyGUI.png?raw=true)

After the GTK+ libraries had been imported, I have used the Builder constructor for generating a new window like object. After all actions being caught with the proper methods (on_window1_destroy, on_button1_clicked, etc.), the main window is showed and the gtk main loop starts to catch signals.

Before the plot is generated, the .CSV data source file must be chosen:

![Open file](https://github.com/radubm1/pyGUI/blob/master/myproj/radum/pyGUI_open.png?raw=true)

When the desired button from the toolbar is clicked, the modal window with the appropiate plot pops in:

![plot](https://github.com/radubm1/pyGUI/blob/master/myproj/radum/pyGUI_plot.png?raw=true)

We performed a simple data series analysis on a .CSV data file using the describe () method applied to the df dataframe object:

![](https://github.com/radubm1/pyGUI/blob/master/myproj/radum/stat1.png)

For a complex analysis we used the summary () method applied to a m object that implements the least squares method in estimating the regression equation parameters:

![](https://github.com/radubm1/pyGUI/blob/master/myproj/radum/stat2.png)

Thank you!
