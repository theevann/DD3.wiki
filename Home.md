# DD3 wiki

To create a dd3 project to be run with the gdo framework:

The gdo implies to use App.cshtml and Control.cshtml.
The structure already present in these files allows you to easily create a new "visualization" configuration.
We will suppose that you use the structure provided in this introduction.

##SETUP

To define a new configuration, that is a new visualization, you will need to :
* Add a new configuration file
* Define the function that will run the visualization in App.cshtml
* Define the controller function to run in Control.cshtml (Optionnal if your vizualisation doesn't require a controller)


1.  Add a configuration file inside the Configuration folder, name it and inside copy: 
 ```javascript
 {
     "id": myVizId,
 }
 ```

 _You should replace 'myVizId' with an id that isn't yet given to any other dd3 visualization._
 
2.  Define the function to be run when you select the new configuration    
 Inside App.cshtml, you should see several functions defined this way :
 ```javascript
 test_bench['anId'] = function () { ... };
 test_bench['anotherId'] = function () { ... };
 ```

 Add such a function to the file, just before the "launcher" is executed:
 ```javascript
 test_bench['myVizId'] = function () {
     // Here will go your code
 };
 ```

3. Define the controller function the same way at the end of Control.cshtml (if needed) 
 ```javascript
 test_bench['myVizId'] = function () {
     // Here will go your control code
 };
 ```

## Creation of a basic scatterplot
To best way to think when using dd3 is to consider that you are writing a code for the global cave as if for one screen. Specifically, all dimensions have to be provided globally (with cave dimensions).    
When displaying a scatterplot, you will proceed in few steps:
* First, you need to get the data dimensions to adapt the scale domain and to request only the part of the data you need. For this purpose, dd3 provide the function "dd3.getDataDimensions" which takes 


2. Adapt your d3 code :	
	* The data :	
		Get your data for the scatter plot. You may provide a X scale and a Y scale, in which case these scales will be used to partition the data.		
		`data = dd3.getData(xScale, yScale);`	

	* The svg :
		You need to get the svg element added for you by dd3 : 		
		`var svg = dd3.svgCanvas`	
	
	* Say which data to send, for example :			
		`svg.selectAll(".dot")`		
		`.data(data).enter()`		
		`.append("circle")`		
		`.attr("r", 5)`		
		`.attr("cx", function (d) { return xScale(d.x); })`	
		`.attr("cy", function (d) { return yScale(d.y); })`	
		`.style("fill", function (d, i) { return "black"; })`	
		`.send();`	