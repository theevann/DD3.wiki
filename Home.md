# DD3 wiki

To create a dd3 project :

_This version only works for displaying a static scatterplot_

1. Initialize :

	* Include all libraries (signalR, jQuery, peer.js, d3.js)  
	`<script src="Scripts/d3.js"></script>`  
	`<script src="Scripts/peer.js"></script>`  
	`<script src="Scripts/jquery-1.10.2.min.js"></script>`  
	`<script src="Scripts/jquery.signalR-2.2.0.min.js"></script>`  
	`<script src="signalr/hubs"></script>`

	_(Be sure to have the same signalR version as the one used on the server)_

	* Include dd3.js  
	`<script src="Scripts/dd3.v0.js"></script>`

	* Listen to the ready state event, fired once dd3 is ready and connected to peer.js and signalR  
	`dd3.on('ready', function () {`	  
		`//Your code here`	
	`});`

2. Adapt your d3 code :
	* The scale :	
		`xScale = dd3.scale.linear().range([0, dd3.cave().svgWidth]).toLocalLeft();`	
		`yScale = dd3.scale.linear().range([dd3.cave().svgHeight, 0]).toLocalTop();`	
	_(This tells dd3 to adapt this scale to the current screen dimensions (height or width))_

	* The axis :	
		`xAxis = dd3.svg.axis().scale(xScale).orient("bottom");`	
		`yAxis = dd3.svg.axis().scale(yScale).orient("left");`	
	_(Just change d3 into dd3 to make the axis translate to their right position in the browser)_	
	
	* The data :	
		Get your data for the scatter plot. You may provide a X scale and a Y scale, in which case these scales will be used to partition the data.	
		`data = dd3.getData(xScale, yScale);`	
	* The svg :
		You need to add a svg element as follows	
		`var svg = dd3.select("body").append("svg")`	
		    `.attr("width", dd3.browser().width)`	
		    `.attr("height", dd3.browser().height)`	
		    `.append("g")`	
		    `.attr("transform", "translate(" + dd3.browser().margin.left + "," + dd3.browser().margin.top + ")");`
		(==> To be changed, dd3 has to provide himself the svg element to avoid problems)	
	* Say which data to send (only circles for now), for example :	
		`svg.selectAll(".dot")`		
		`.data(data).enter()`		
		`.append("circle")`		
		`.attr("r", 5)`		
		`.attr("cx", function (d) { return xScale(d['x']); })`	
		`.attr("cy", function (d) { return yScale(d['y']); })`	
		`.style("fill", function (d, i) { return "black"; })`	
		`.send();`	