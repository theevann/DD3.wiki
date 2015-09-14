Here you can find all specific public functions and fields (re)defined by dd3

### Contents:
* [I - dd3](User-documentation#i---dd3)
* [II - Selection](User-documentation#ii---selection)
* [III - Transitions](User-documentation#iii---transitions)

***

## I - dd3

### Useful fields
<a name="dd3_svgCanvas" href="User-documentation#dd3_svgCanvas">#</a> dd3.<b>svgCanvas</b>

* __Type__: Field (d3 selection)
* __Use__: This is a d3 selection containing the svg element on which to draw. It is often useful to define a local variable storing it : `var svg = dd3.svgCanvas;`. (Note that this is note the root svg element but a group appended to it. You must **not** use the root svg directly).

<a name="dd3_peers" href="User-documentation#dd3_peers">#</a> dd3.<b>peers</b>

* __Type__: Field (Object)
* __Use__: This is the peer object created by dd3. You shouldn't use its methods directly. You can access many useful fields like peers.id (the peer id), peers.peers (a 2 dimensionnal array of the other peers in the cave) and peers.peer (the initial peer created by Peer.js).

<a name="dd3_cave" href="User-documentation#dd3_cave">#</a> dd3.<b>cave</b>

* __Type__: Field (Object)
* __Use__: Store global information about the current cave configuration. You can retrieve information like the number of columns, rows, the global margins. You can also access the width and height of the cave. Note that except specific occasion, you shouldn't use the fields `dd3.cave.width` and `dd3.cave.height` but rather `dd3.cave.svgWidth` and `dd3.cave.svgHeight`. The svgWidth and svgHeight fields take into account global margins and therefore define the actual available svg width and height you should use for display.

<a name="dd3_browser" href="User-documentation#dd3_browser">#</a> dd3.<b>browser</b>

* __Type__: Field (Object)
* __Use__: Store information about the current browser configuration. You can retrieve information like the browser clientId, the row and column, the local margins. You can also access the width and height of the browser. Note that except specific occasion, you shouldn't use the fields `dd3.browser.width` and `dd3.browser.height` but rather `dd3.browser.svgWidth` and `dd3.browser.svgHeight`. The svgWidth and svgHeight fields take into account (local) margins and therefore define the actual available svg width and height on this specific screen.

### Getting and listening to State
<a name="dd3_state" href="User-documentation#dd3_state">#</a> dd3.<b>state</b>()

* __Type__: Function
* __Parameter__: ()
* __Return value__: A string containing the current state
* __Use__: Can be used to test dd3 state. State may be one of these : ['connecting', 'ready', 'fatal'].
* __Example__:
```javascript
if (dd3.state() === "ready") {
    launchViz();
} 
```

<a name="dd3_on" href="User-documentation#dd3_on">#</a> dd3.<b>on</b>(state, listenerFunction)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: A Boolean value (true if state exist, false otherwise)
* __Use__: Used to register listener for dd3 state changes. the function listenerFunction will be called when the state changes to state. Note that if state is already the one specified, the function won't be triggered. State may be one of these : ['connecting', 'ready', 'fatal']. The main use is to wait for the ready event.
* __Example__:
```javascript
if (dd3.state() === "ready") {
    launchViz();
}  else {
    dd3.on('ready', launchViz);
}
```

### Synchronizing
<a name="dd3_synchronize" href="User-documentation#dd3_synchronize">#</a> dd3.<b>synchronize</b>(<i>callback</i>)

* __Type__: Function
* __Parameter__: (Function)
* __Return value__: Undefined
* __Use__: Send a 'synchronize signal' to the server. Once every browsers have sent this signal, the server will answer back to everyone and dd3 will then trigger the callback. This allows you for example to resynchronize an animation that indefinitely repeat through timeout, or to be sure to trigger some events in the same time.
* __Example__:
```javascript
var f = function () {
    animate();
    setTimeout(dd3.synchronize.bind(null, f), 10000);
};

```

### Position
<a name="dd3_position" href="User-documentation#dd3_position">#</a> dd3.<b>position</b>(<i>context1, range1, context2, range2</i>)

* __Type__: Function
* __Parameter__: (String, String, String, String)
* __Return value__: a position object containing 2 functions: left and top.
* __Use__: The position object functions can convert an element position from one range of a context to another.     
Possible range are: "global" (relative to cave), "local" (relative to browser).    
Possible context are: "html" (without global margin), "svg" (with global margin).    
You shoudn't have to use the context "html" as all the displaying are made inside the "svg".
* __Example__:
```javascript
var p = dd3.position('svg', 'local', 'svg', 'global');
p.left(0); // Gives the distance from the screen left side to the svg left side;
p.top(0); // Gives the distance from the screen top side to the svg top side;
```

<a name="dd3_position_svg" href="User-documentation#dd3_position_svg">#</a> dd3.<b>position</b>.<b>svg</b>

* __Type__: Field (Object)
* __Use__: This object contains two integer "left" and "top" that defines the distance from the screen left/top side to the global svg left/top side.

<a name="dd3_position_html" href="User-documentation#dd3_position_html">#</a> dd3.<b>position</b>.<b>html</b>

* __Type__: Field (Object)
* __Use__: This object contains two integer "left" and "top" that defines the distance from the screen left/top side to the global html left/top side.

### Data Request
<a name="dd3_getDataDimensions" href="User-documentation#dd3_getDataDimensions">#</a> dd3.<b>getDataDimensions</b>(<i>dataId, callback</i>)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: Undefined
* __Use__: Request data dimensions of the data with given Id. The callback function is called when data is received with the dimensions as argument. The data must be present in the configuration file of the visualization. If an error is thrown, the callback will still be called passing as argument an object containing an attribute "error".
* __See also__: [Getting data dimensions for a scatterplot](./Example:-Scatterplot#1-getting-the-data-dimensions)
* __Example__:
```javascript
dd3.getDataDimensions('dataId', function (dim) {
    var xDomain = [dim.x.min, dim.x.max],
        yDomain = [dim.y.min, dim.y.max];

    // Setup Scales
    xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain(xDomain);
    yScale = dd3.scale.linear().range([dd3.cave.svgHeight, 0]).domain(yDomain);
    
    // Then you can request data using the scales...
});
```

<a name="dd3_getPointData" href="User-documentation#dd3_getPointData">#</a> dd3.<b>getPointData</b>(<i>dataName, dataId, callback[, scaleX, scaleY, xKey, yKey, keys]</i>)

* __Type__: Function
* __Parameter__: (String, String, Function[, d3.scale, d3.scale, String, String, String[]])
* __Return value__: Undefined
* __Use__: Request data with given Id. The callback function is called when data is received with the data as argument. You also should provide scales. These scales will link a domain to a range. The domain must be from the data dimensions and the range must be relative to the cave dimensions. This way you tell dd3 which part of the data you want to use __GLOBALLY__ and which part of the cave you want to use, again __GLOBALLY__. DD3 will then request the part of the data corresponding to each screen. If an error is thrown, the callback will still be called passing as argument an object containing an attribute "error".   Arguments descriptions:
    * dataName : The name to give to the data request. A same dataId can be requested many times with different arguments and therefore you need to provide a name to uniquely identify each request.
    * dataId : The unique Id of the data to request.
    * callback : The function to call when data are received (data will be passed as argument).
    * xScale : the horizontal scale to be used to determine which part of the data to request. If not provided, it will take as domain the min and max of the data dimension with the xKey provided and as range the whole cave SVG width.
    * yScale : the vertical scale to be used to determine which part of the data to request. If not provided, it will take as domain the min and max of the data dimension with the yKey provided and as range the whole cave SVG height.
    * xKey : the key in the data to be used as horizontal value and that is wanted in the data response. Default to 'x'.
    * yKey : the key in the data to be used as vertical value and that is wanted in the data response. Default to 'y'.
    * keys : keys to include in the response data object. Note that if you specify this field, you will have to include the xKey and yKey as well if you want to get them in the response object. (Specifying an empty array [] will return no keys). Default to null, in which case the response will include all existing keys.
* __See also__: [Getting data for a scatterplot](./Example:-Scatterplot#2-getting-the-data)
* __Example__:
```javascript
dd3.getDataDimensions('dataId', function (dim) {
    var xDomain = [dim.x.min, dim.x.max],
        yDomain = [dim.y.min, dim.y.max];

    // Setup Scales
    xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain(xDomain);
    yScale = dd3.scale.linear().range([dd3.cave.svgHeight, 0]).domain(yDomain);
    
    dd3.getPointData('pointData', 'dataId', draw, xScale, yScale);
});

var draw = function (data) {
    // Here you can display your data
};
```

<a name="dd3_getPathData" href="User-documentation#dd3_getPathData">#</a> dd3.<b>getPathData</b>(<i>dataName, dataId, callback[, scaleX, scaleY, xKey, yKey, keys, approximation]</i>)

* __Type__: Function
* __Parameter__: (String, String, Function[, d3.scale, d3.scale, String, String, String[], int])
* __Return value__: Undefined
* __Use__: Request data with given Id. The callback function is called when data is received with the data as argument. Please refer to [[dd3.getPointData|User-documentation#dd3_getPointData]] for more explanations and arguments description.    
In order to get only part of the points while still beeing acurate in ploting the path, dd3 will give back more points than there are inside the screen. More precisely, it will ensure that in the received data there are at least _approximation_ points before and after each point that is inside the screen.
* __Example__:
```javascript
dd3.getDataDimensions('dataId', function (dim) {
    var xDomain = [dim.x.min, dim.x.max],
        yDomain = [dim.y.min, dim.y.max];

    // Setup Scales
    xScale = dd3.scale.linear().range([0, dd3.cave.svgWidth]).domain(xDomain);
    yScale = dd3.scale.linear().range([dd3.cave.svgHeight, 0]).domain(yDomain);
    
    dd3.getPathData('pathData', 'dataId', draw, xScale, yScale);
});

var draw = function (data) {
    // Here you can display your data
};
```

<a name="dd3_getBarData" href="User-documentation#dd3_getBarData">#</a> dd3.<b>getBarData</b>(<i>dataName, dataId, callback, scale[, orderingKey, keys, orientation)]</i>)

* __Type__: Function
* __Parameter__: (String, String, Function, d3.scale[, String, String[], String])
* __Return value__: Undefined
* __Use__: Request data with given Id. The callback function is called when data is received with the data as argument. Please refer to [[dd3.getPointData|User-documentation#dd3_getPointData]] for more explanations and arguments description.    
The scale provided has to be an **ordinal scale**.    
Here, you should choose the orientation of the barChart among : ("bottom", "top", "left", "right"). Default is "bottom".    
You can also to provide a key on which to order the data (default is null, which doesn't reorder the data).
* __Example__:
```javascript
dd3.getDataDimensions('dataId', function (dim) {
    var xDomain = d3.range(dim.length),
        yDomain = [dim.y.min, dim.y.max];

    // Setup Scales
    xScale = dd3.scale.ordinal().rangeBands([0, dd3.cave.svgWidth], 0.2).domain(xDomain);
    yScale = dd3.scale.linear().range([dd3.cave.svgHeight, 0]).domain(yDomain);
    
    dd3.getBarData('barData', 'dataId', draw, xScale, 'gdp');
});

var draw = function (data) {
    // Here you can display your data
};
```

## II - Selection
### Watching Elements
DD3 will by default watch everything appended into the dom. To tell dd3 not to watch changes on an object (axis for example), you need to specify it clearly using `unwatch`.

<a name="selection_unwatch" href="User-documentation#selection_unwatch">#</a> selection.<b>unwatch</b>()

* __Type__: Function
* __Parameter__: ()
* __Return value__: The "this" context
* __Use__: To tell dd3 not to watch the changes on the selection's elements. This will automatically call unwatch on all the element's children.
* __Example__:
```javascript
dd3.svgCanvas
    .append("g")
    .unwatch()
    .call(yAxis);
// Here we use unwatch to ignore the axis as they will be displayed by all browsers
```

<a name="selection_watch" href="User-documentation#selection_watch">#</a> selection.<b>watch</b>()

* __Type__: Function
* __Parameter__: ()
* __Return value__: The "this" context
* __Use__: To tell dd3 to watch the changes on the selection's elements. This will **not** watch automatically the element's children.
* __Example__:
```javascript
```

## III - Transitions
### Redefined functions
<a name="transition_ease" href="User-documentation#transition_ease">#</a> transition.<b>ease</b>(name)

* __Type__: Function
* __Parameter__: (String)
* __Return value__: The "this" context
* __Use__: Identical to d3's use. However, you cannot pass a function as argument. If you want to use a custom ease function, you need to define it with `dd3.defineEase` and to use the name you have given as the argument of the ease function.
* __See also__: [[dd3.defineEase|User-documentation#dd3_defineEase]]
* __Example__:
```javascript
// With d3 built-in ease
rect.transition()
    .duration(1000)
    .attr('x', '42')
    .ease("cubic");
```
```javascript
// With a custom ease function
dd3.defineEase("customLinearEase", d3.ease('linear')); // This is just for the example

rect.transition()
    .duration(1000)
    .attr('x', '42')
    .ease("customLinearEase");
```


<a name="transition_tween" href="User-documentation#transition_tween">#</a> transition.<b>tween</b>(name, factoryName)

* __Type__: Function
* __Parameter__: (String, String)
* __Return value__: The "this" context
* __Use__: Identical to d3's use. However, you shouldn't pass a function for the factory argument. Instead, you need to define it with `dd3.defineTween` and to use the name you have given as the argument of the tween function.
* __See also__: [dd3.defineTween](User-documentation#dd3_defineTween)
* __Example__:
```javascript
// You need to define your tween first
dd3.defineTween("myTween", function () {
    return function (t) {
        this.setAttribute("x", 42 * t);
    }
});

rect.transition()
    .duration(1000)
    .tween('name', 'myTween');
```

<a name="transition_attrTween" href="User-documentation#transition_attrTween">#</a> transition.<b>attrTween</b>(name, tweenName)

* __Type__: Function
* __Parameter__: (String, String)
* __Return value__: The "this" context
* __Use__: Identical to d3's use. However, you shouldn't pass a function for the tween argument. Instead, you need to define it with `dd3.defineAttrTween` and to use the name you have given as the argument of the tween function.
* __See also__: <a href="User-documentation#dd3_defineAttrTween">dd3.defineAttrTween</a> 
* __Example__:
```javascript
// You need to define your tween first
dd3.defineAttrTween('myTween', function () {
    return function (t) {
        return 42 * t;
    }
});

rect.transition()
    .duration(1000)
    .attrTween('x', 'myTween');
```

<a name="transition_styleTween" href="User-documentation#transition_styleTween">#</a> transition.<b>styleTween</b>(name, tweenName[, priority])

* __Type__: Function
* __Parameter__: (String, String[, String])
* __Return value__: The "this" context
* __Use__: Identical to d3's use. However, you shouldn't pass a function for the tween argument. Instead, you need to define it with `dd3.defineStyleTween` and to use the name you have given as the argument of the tween function.
* __See also__: <a href="User-documentation#dd3_defineStyleTween">dd3.defineStyleTween</a> 
* __Example__:
```javascript
// You need to define your tween first
dd3.defineStyleTween('myTween', function (d, i, a) {
    return d3.interpolate(a, "#424242");
});

rect.transition()
    .duration(1000)
    .styleTween('fill', 'myTween');
```

### Added functions
<a name="transition_precision" href="User-documentation#transition_precision">#</a> transition.<b>precision</b>(value)

* __Type__: Function
* __Parameter__: (Double)
* __Return value__: The "this" context
* __Use__: The "precision" of the recipients simulation with **0 < value <= 1**. The lower the value is, the better the simulation will be and the longer it will take time to compute. Internally, dd3 will simulate the position of the object _1/value_ times to guess the recipients of the transition. To keep the approximation correct, the value should remain under 0.1. Note that if many transitions have to be simulated simultaneously, the lowest precision will be used. Default to 0.01.
* __Example__:
```javascript
thoushandsOfObjects.transition()
    .duration(1000)
    .precision(0.1)
    .attr('x', 42);
```

<a name="dd3_defineEase" href="User-documentation#dd3_defineEase">#</a> dd3.<b>defineEase</b>(name, function)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: The name if 'function' is given - the function with the corresponding name otherwise
* __Use__: Register an ease function to be provided later to `transition.ease`. Allow to retrieve previously registered functions providing their name.
* __See also__: <a href="User-documentation#transition_ease">transition.ease</a> 
* __Example__:
```javascript
// See transition.ease for a more complete example.
```

<a name="dd3_defineTween" href="User-documentation#dd3_defineTween">#</a> dd3.<b>defineTween</b>(name, function)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: The name if 'function' is given - the function with the corresponding name otherwise
* __Use__: Register a tween function to be provided later to `transition.tween`. Allow to retrieve previously registered functions providing their name.
* __See also__: <a href="User-documentation#transition_tween">transition.tween</a> 
* __Example__:
```javascript
// See transition.tween for a more complete example.
```

<a name="dd3_defineAttrTween" href="User-documentation#dd3_defineAttrTween">#</a> dd3.<b>defineAttrTween</b>(name, function)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: The name if 'function' is given - the function with the corresponding name otherwise
* __Use__: Register a tween function to be provided later to `transition.attrTween`. Allow to retrieve previously registered functions providing their name.
* __See also__: <a href="User-documentation#transition_attrTween">transition.attrTween</a> 
* __Example__:
```javascript
// See transition.attrTween for a more complete example.
```

<a name="dd3_defineStyleTween" href="User-documentation#dd3_defineStyleTween">#</a> dd3.<b>defineStyleTween</b>(name, function)

* __Type__: Function
* __Parameter__: (String, Function)
* __Return value__: The name if 'function' is given - the function with the corresponding name otherwise
* __Use__: Register a tween function to be provided later to `transition.styleTween`. Allow to retrieve previously registered functions providing their name.
* __See also__: <a href="User-documentation#transition_styleTween">transition.styleTween</a> 
* __Example__:
```javascript
// See transition.styleTween for a more complete example.
```