# DD3 wiki

To create a dd3 project to be run with the gdo framework:

The gdo implies to use App.cshtml and Control.cshtml.
The structure present in these files allows you to easily provide a new "test" file to test.
We will suppose you use the structure provided for this introduction.

##SETUP

To define a new configuration, that is a new visualization, you will need to :
- Add a configuration file
- Define the function that will run the visualization in App.cshtml
- Define the controller to run in Control.cshtml (Optionnal if your vizualisation doesn't require a controller)


1. Add a configuration file inside the Configuration folder, give it a name and inside write : 
```javascript
{
    "id": myId,
}
```

You should replace 'myId' with an id that isn't yet given to any other dd3 visualization.

2. Define 



1. Initialize :

	* Include all libraries (signalR, jQuery, peer.js, d3.js)  
	`<script src="Scripts/d3.js"></script>`  
	`<script src="Scripts/peer.js"></script>`  
	`<script src="Scripts/jquery-1.10.2.min.js"></script>`  
	`<script src="Scripts/jquery.signalR-2.2.0.min.js"></script>`  

	_(Be sure to have the same signalR version as the one used on the server)_

	* Include dd3.js  
	`<script src="Scripts/dd3.v0.js"></script>`

	* Listen to the ready state event, fired once dd3 is ready and connected to peer.js and signalR  
	`dd3.on('ready', function () {`	  
		`//Your code here`	
	`});`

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