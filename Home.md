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
     "id": "myVizId",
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

3. Define the controller function the same way at the end of Control.cshtml (if needed):
 ```javascript
 test_bench['myVizId'] = function () {
     // Here will go your control code
 };
 ```

## Creation of a basic scatterplot
The best way to think when using dd3 is to consider that you are writing code for the global cave as if for one screen. Specifically, all dimensions have to be provided globally (with cave dimensions).        
When displaying a scatterplot, you will proceed in few steps:
* Getting the data dimensions    
* Getting the data itself    
* Displaying the data    


### 1. Getting the data dimensions    
First, you need to get the data dimensions to adapt the scale domain and to request only the part of the data you need. For this purpose, dd3 provide the function `dd3.getDataDimensions` which takes 2 arguments : the id of the data and the callback function to call once the dimensions are received.   
 
You can for example write the callback inline:
```javascript
dd3.getDataDimensions('myData', function (dimensions) {
    // Here you can use dimensions
});
```
To be retrieved this way, the data has to be already defined in the Configuration file. For this example, we can use:
 ```javascript
 {
     "id": "myVizId",
     "data": {
         "myData": [{"x":0,"y":1},{"x":0.8,"y":0.6967067093471654},{"x":1.6,"y":-0.029199522301288815},{"x":2.4,"y":-0.7373937155412454},{"x":3.2,"y":-0.9982947757947531},{"x":4,"y":-0.6536436208636119},{"x":4.8,"y":0.0874989834394464},{"x":5.6,"y":0.7755658785102495},{"x":6.4,"y":0.9931849187581926},{"x":7.2,"y":0.6083513145322546},{"x":8,"y":-0.14550003380861354},{"x":8.8,"y":-0.811093014061656},{"x":9.6,"y":-0.984687855794127},{"x":10.4,"y":-0.5609842574272288},{"x":11.2,"y":0.2030048638187504},{"x":12,"y":0.843853958732492},{"x":12.8,"y":0.9728325656974354},{"x":13.6,"y":0.511703992453149},{"x":14.4,"y":-0.25981735621375585},{"x":15.2,"y":-0.8737369830110802},{"x":16,"y":-0.9576594803233847},{"x":16.8,"y":-0.46067858741136253},{"x":17.6,"y":0.31574375491924334},{"x":18.4,"y":0.9006401723847685},{"x":19.2,"y":0.9392203466968708},{"x":20,"y":0.40808206181339196},{"x":20.8,"y":-0.37059332583764143},{"x":21.6,"y":-0.9244717749141217},{"x":22.4,"y":-0.9175780505318613},{"x":23.2,"y":-0.35409379339635894},{"x":24,"y":0.424179007336997},{"x":24.8,"y":0.9451505141481711},{"x":25.6,"y":0.8928064017629097}]
     }
 }
 ```

The argument dimensions of the callback is an object that will includes for each key in a data reading the min and the max of this key. The property _"length"_ will also contain the number of readings in the data. It should look like this :
```javascript
{
    "x": {
        "min": 0,
        "max": 25.6
    },
   "y": {
        "min": -0.998294775794753,
        "max": 1
    },
    "length": 33
}
```

### 2. Getting the data

Once this is done we can create some d3 scales to request data. To request data for different types of visualization, dd3 provide a few functions (see request data section for more on this). The function we need when we simply want for each screen to get points that falls in the screen is `dd3.getPointData`.

The complete prototype of this function is:
````javascript`
dd3.getPointData = function (String dataName, String dataId, function callback, d3.scale scaleX, d3.scale scaleY, String xKey, String yKey, String[] keys)
```
Let's break this down:    
Needed arguments:
* dataName : Since you can request a same dataId many times with different options (path, graph, different scales ...), you need to provide a name to uniquely identify this request. If you plan just to request the data with this id once, you can just give the dataName the same value as dataId.
* dataId : the unique Id of the data to request. Here "myData".
* callback : the function to call when data are received since the request is asynchronous.

Optional arguments:
* xScale : the horizontal scale to be used to determine which part of the data to request. You need to provide a scale that will link a domain (from the data dimensions) to a range (from the cave dimensions), thus telling which part of the data you want to use __GLOBALLY__ and which part of the cave you want to use, again __GLOBALLY__. If not provided, it will take as domain the min and max of the data dimension with the xKey provided and as range the whole cave SVG width.
* yScale : the vertical scale to be used to determine which part of the data to request. If not provided, it will take as domain the min and max of the data dimension with the yKey provided and as range the whole cave SVG height.
* xKey : the key in the data to be used as horizontal value and that is wanted in the data response. Default to 'x'.
* yKey : the key in the data to be used as vertical value and that is wanted in the data response. Default to 'y'.
* keys : keys to include in the response data object. Note that you have to include the xKey and yKey as well if you specify this field to get them in the response object. (Specifying an empty array [] will return no keys). Default to null, in which case the response will include all existing keys.

If something goes wrong or you made a mistake when providing arguments, the console log will display error messages and the callback won't be called.

So first, let's create the d3 scales we need : 
```javascript
xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain([dimensions.x.min - 1, dimensions.x.max + 1]);
yScale = dd3.scale.linear().range([dd3.cave.svgHeight, 0]).domain([dimensions.y.min - 1, dimensions.y.max + 1]);
```
Here, we use linear scales. We precise the range using the cave dimensions stored in `dd3.cave.svgWidth` and `dd3.cave.svgHeight`. Then we precise the domain using the `dimensions` variable got from our previous request.    Here, we decide to leave some space between the axis and the scatterplot (with `dimensions.x.min - 1` ...) in order not to have points on the axis.    
    
Providing scale makes it really easy to manage the space on the screen if you want for instance to have many graphs on the same page. If you have wanted just to take half the available width for this scatterplot, you could have written `.range([0, dd3.cave.svgWidth / 2])`.

The code by now should look like this:
```javascript
test_bench['myVizId'] = function () {
	var xScale, yScale;

	dd3.getDataDimensions('myData', function (dimensions) {

		xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain([dimensions.x.min - 1, dimensions.x.max + 1]);
		yScale = dd3.scale.linear().range([0, dd3.cave.svgHeight]).domain([dimensions.y.min - 1, dimensions.y.max + 1]);

	});
};
```

Now, let's request the data: 
```javascript
dd3.getPointData('scatterplot', 'myData', function (data) {
    // Here you can play with the data
}, xScale, yScale);
```

### 3. Displaying the data

Now that we have the data, we can display it !    
To write a more readable and reusable code, let's define a draw function used as callback for the data request.
```javascript
test_bench['myVizId'] = function () {
	var xScale, yScale;

	dd3.getDataDimensions('myData', function (dimensions) {

		xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain([dimensions.x.min - 1, dimensions.x.max + 1]);
		yScale = dd3.scale.linear().range([0, dd3.cave.svgHeight]).domain([dimensions.y.min - 1, dimensions.y.max + 1]);

        dd3.getPointData('scatterplot', 'myData', draw, xScale, yScale);
	});
        
    var draw = function (data) {
        // Here you can play with the data
    };
};
```

And then we add axis: 
```javascript
var draw = function () {
	var svg = dd3.svgCanvas;

	// Setup Axis
	var xAxis = d3.svg.axis().scale(xScale).orient("bottom"),
	    yAxis = d3.svg.axis().scale(yScale).orient("left");

	// x-axis
	svg.append("g")
	  .unwatch()
	  .attr("class", "x axis")
	  .attr("transform", "translate(" + [0, dd3.cave.svgHeight] + ")")
	  .call(xAxis);

	// y-axis
	svg.append("g")
	  .unwatch()
	  .attr("class", "y axis")
	  .attr("transform", "translate(" + [0, 0] + ")")
	  .call(yAxis);
};
```

Here there are a few things to note: 
* We can retrieve the svg on which to draw with `dd3.svgCanvas`.
* We draw the axis as if it was on a big screen, so we have to translate the x axis by `[0, dd3.cave.svgHeight]`
* By default, all appended objects are watched by dd3 for modification in order to send them in the case they have to be displayed across other browsers. As we plot the axis on each browser, we don't want dd3 to replicate them on other browsers so we tell him not to watch the changes made to the groups containing the axis with the function `unwatch`. Everything inside a non watched groups will not be watched.

The rest should be pretty clear as it's d3 code.

And finally, we can display the data as a scatterplot: 
```javascript
var scatterGroup = svg.append("g").attr("id", "dd3_myScatterplot");
scatterGroup.selectAll("circle")
	.data(data)
	.enter()
	.append("circle")
	.attr("cx", function (d) { return xScale(d.x); })
	.attr("cy", function (d) { return yScale(d.y); })
	.attr("r", 3)
	.style("fill", function (d, i) { return "black"; })
	.style("stroke", "red");
```

Nothing should be too surprising in the above code. However the first line is more important than it may looks, and especially `.attr("id", "dd3_myScatterplot")`.    

__dd3 ways of ordering elements__    
When dd3 sends an element, it is given an order attribute that depends on the sender (browser) position in the cave and the position of the element in the sender dom. This way of doing guarantes to have a global ordering of all elements. Moreover, when an element is sent, dd3 sends along with it all the groups that it is inside and then re-creates in the receiver's dom the sender's dom hierarchy for this element.

So, when you append circles to the svgCanvas, due to the global ordering, all circles sent to an other browser may end up inserted at the top of the svg or at the end. And if you have other objects than just the circles in your svg, then the circles may be appended above or under them depending on the sender/receiver.

To overcome this issue, we can tell dd3 that some groups are global and will exist in every browsers. Therefore, dd3 can take such a group as reference and only recreate the sender's dom hierarchy from this reference group on, and not from the svg root element. The way to tell dd3 to consider a group as global is to add at the beggining of the group id "dd3_". When dd3 sends an element, he will go up the dom tree starting from this element to build the dom subtree it has to send to the receiver. As soon as it encounters the pattern "dd3_" at the beggining of a group id, it will stop and send the "dom subtree" built so far.

So, this innocent line : `svg.append("g").attr("id", "dd3_myScatterplot")` actually carries a lot of meaning.

### Final Code
```javascript
test_bench['myVizId'] = function () {
	var xScale, yScale;

	dd3.getDataDimensions('myData', function (dimensions) {

		xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain([dimensions.x.min - 1, dimensions.x.max + 1]);
		yScale = dd3.scale.linear().range([0, dd3.cave.svgHeight]).domain([dimensions.y.min - 1, dimensions.y.max + 1]);

		dd3.getPointData('pointData', 'myData', function (d) {
			data = d;
			draw();
		}, xScale, yScale);

		dd3.getPathData('pathData', 'myData', function (d) {
			pathData = d;
			draw();
		}, xScale, yScale, 'x', 'y');

	});
	
	var draw = function () {
		var svg = dd3.svgCanvas,
			scatterGroup = svg.append("g").attr("id", "dd3_myScatterplot");

		// Setup Axis
		var xAxis = d3.svg.axis().scale(xScale).orient("bottom"),
			yAxis = d3.svg.axis().scale(yScale).orient("left");

		// x-axis
		svg.append("g")
		  .unwatch()
		  .attr("class", "x axis")
		  .attr("transform", "translate(" + [0, dd3.cave.svgHeight] + ")")
		  .call(xAxis);

		// y-axis
		svg.append("g")
		  .unwatch()
		  .attr("class", "y axis")
		  .attr("transform", "translate(" + [0, 0] + ")")
		  .call(yAxis);
		
		scatterGroup.selectAll("circle")
			.data(data)
			.enter()
			.append("circle")
			.attr("cx", function (d) { return xScale(d.x); })
			.attr("cy", function (d) { return yScale(d.y); })
			.attr("r", 3)
			.style("fill", "black");
	};
};
```