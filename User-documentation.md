Here you can find all specific functions and attributes defined by dd3
***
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

<a name="dd3_position" href="User-documentation#dd3_position">#</a> dd3.<b>position</b>.<b>svg</b>

* __Type__: Field (Object)
* __Use__: This object contains two integer "left" and "top" that defines the distance from the screen left/top side to the global svg left/top side;

<a name="dd3_position" href="User-documentation#dd3_position">#</a> dd3.<b>position</b>.<b>html</b>

* __Type__: Field (Object)
* __Use__: This object contains two integer "left" and "top" that defines the distance from the screen left/top side to the global html left/top side;
