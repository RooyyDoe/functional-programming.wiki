# D3.js - Radar Chart or Spider Chart - Adjusted from radar-chart-d3

I am using the library that [Nadieh Bremer](https://bl.ocks.org/nbremer) made for a radar chart. This library is also redesigned through the same person that made it. she wanted to redesign one of her first made d3 libraries and that is the [exact](http://bl.ocks.org/nbremer/21746a9668ffdf6d8242) one I am going to use for my visualization. I will breakdown her code in this file.

***

### Props of the ```radarChart function()```

This are the main props that are used in the radarChart function. You can change the different elements that are declared here. It is mostly styling and editing for example the witdh and height of the circle. All these props are coming back later in the d3 function when they get used.

```javascript
export default function RadarChart(id, data) {
   let cfg = {
	w: 1200, 
	h: 520, 
	margin: { top: 40, right: 40, bottom: 40, left: 40 }, 
	levels: 4, 
	maxValue: .75, 
	labelFactor: 1.1, 
	wrapWidth: 60, 
	opacityArea: 0.3,
	dotRadius: 3, 
	opacityCircles: .7, 
	strokeWidth: 2, 
	roundStrokes: false, 
	color: d3.scale.category10() 
};

```
<details> 
<summary> CFG Object</summary>


```
> w: Gives the width of the circle
> h: Gives the Height of the circle
> margin: The margins of the SVG
> levels: How many levels or inner circles should there be drawn
> maxValue: value of the biggest circle in the radarChart
> labelFactor: How much further than the radius of the outer circle the labels should be placed
> wrapWidth: The number of pixels after which a label needs to be given a new line
> opacityArea: The opacity of the area of the blob
> dotRadius: The size of the colored circles of each blob
> opacityCircles: The opacity of the circles of each blob
> strokeWidth: The width of the stroke around each blob
> roundStrokes: determines whether the blobs have sharp corners or smooth/round corners (False/True)
> color: Color function that decides what color each blob will have
```

</details>

***

### `maxValue` of the visualization

This part of the code will calculate the `maxValue` of the data that has been given through. In my data there is one record that has a way bigger percentage than all the other ones and this is giving the radarChart a big spike on one side this is why the radarChart don't looks that good.

```javascript

let maxValue = Math.max(cfg.maxValue, d3.max(data, (i) => {
	return d3.max(i.map((o) => {
		return o.value;
	}));
}));

```

<details> 
<summary> maxValue</summary>

in the `cfg` object there is a variable `maxValue` that has the value `0`

`let maxValue = Math.max(cfg.maxValue, d3.max(data, (i) => {}`

A variable maxValue will be made, and the value will be decided by the function. `Math.max()` is used to get the highest value and returns this. it looks what the value is of `cfg.maxValue` and this is `0` so it has to calculate what the highest value is for this they use the `d3.max` method. 

```
return d3.max(i.map((o) => {
	return o.value;
}));
```

In this part of the code the max value of the data will be calculated and put into new `array` by `.map()` this value will get `returned` back to the function and `Math.max()` will look what value is the highest of the two values. But this will be the `o.value`, because the standard value of maxValue is `0` so everything that is higher will get picked before the standard value will. Unless there is no value at all but then there is no visualization as well.

The biggest value in the data is: **0.4842694561989119**

So the biggest circle of the radarChart will start at 48% +/-


</details>

***

### All the Axis out of the data

this piece of code will get all the axis names out of the data and returns them in the variable `allAxis`. It creates a new array with all the names of the categories in it.

```javascript

let allAxis = (data[0].map( (i) => {
	return i.axis;
})),
	total = allAxis.length,
	radius = Math.min(cfg.w / 2, cfg.h / 2), 
	Format = d3.format('%'), 
	angleSlice = Math.PI * 2 / total; 

```

<details> 
<summary> allAxis</summary>

Looks into the first record of the data to find all the Axis and then returns them in the variable `allAxis` that can be re-used in other parts of the code. the `.map()` makes a new `array` with all the axis in it.

```
let allAxis = (data[0].map( (i) => {
	return i.axis;
}))
```

**Props**

```
> total: Looks how many Axis there are in the data and puts it back into `total`
> radius: Calculates the radius of the outermost circle of the visualization
> Format: gives the percentage format.
> angleSlice: Calculates the width in radians of each "slice"
```

</details>

### Create the container SVG and g

```javascript

	//Remove whatever chart with the same id/class was present before
	d3.select(id).select("svg").remove();
	
	//Initiate the radar chart SVG
	var svg = d3.select(id).append("svg")
			.attr("width",  cfg.w + cfg.margin.left + cfg.margin.right)
			.attr("height", cfg.h + cfg.margin.top + cfg.margin.bottom)
			.attr("class", "radar"+id);
	//Append a g element		
	var g = svg.append("g")
			.attr("transform", "translate(" + (cfg.w/2 + cfg.margin.left) + "," + (cfg.h/2 + cfg.margin.top) + ")");

```

### Glow filter for some extra

```javascript

var filter = g.append('defs').append('filter').attr('id','glow'),
		feGaussianBlur = filter.append('feGaussianBlur').attr('stdDeviation','2.5').attr('result','coloredBlur'),
		feMerge = filter.append('feMerge'),
		feMergeNode_1 = feMerge.append('feMergeNode').attr('in','coloredBlur'),
		feMergeNode_2 = feMerge.append('feMergeNode').attr('in','SourceGraphic');

```

### Draw the Circular grid

```javascript

//Wrapper for the grid & axes
	var axisGrid = g.append("g").attr("class", "axisWrapper");
	
	//Draw the background circles
	axisGrid.selectAll(".levels")
	   .data(d3.range(1,(cfg.levels+1)).reverse())
	   .enter()
		.append("circle")
		.attr("class", "gridCircle")
		.attr("r", function(d, i){return radius/cfg.levels*d;})
		.style("fill", "#CDCDCD")
		.style("stroke", "#CDCDCD")
		.style("fill-opacity", cfg.opacityCircles)
		.style("filter" , "url(#glow)");

	//Text indicating at what % each level is
	axisGrid.selectAll(".axisLabel")
	   .data(d3.range(1,(cfg.levels+1)).reverse())
	   .enter().append("text")
	   .attr("class", "axisLabel")
	   .attr("x", 4)
	   .attr("y", function(d){return -d*radius/cfg.levels;})
	   .attr("dy", "0.4em")
	   .style("font-size", "10px")
	   .attr("fill", "#737373")
	   .text(function(d,i) { return Format(maxValue * d/cfg.levels); });

```

### Draw the axes

```javascript

	//Create the straight lines radiating outward from the center
	var axis = axisGrid.selectAll(".axis")
		.data(allAxis)
		.enter()
		.append("g")
		.attr("class", "axis");
	//Append the lines
	axis.append("line")
		.attr("x1", 0)
		.attr("y1", 0)
		.attr("x2", function(d, i){ return rScale(maxValue*1.1) * Math.cos(angleSlice*i - Math.PI/2); })
		.attr("y2", function(d, i){ return rScale(maxValue*1.1) * Math.sin(angleSlice*i - Math.PI/2); })
		.attr("class", "line")
		.style("stroke", "white")
		.style("stroke-width", "2px");

	//Append the labels at each axis
	axis.append("text")
		.attr("class", "legend")
		.style("font-size", "11px")
		.attr("text-anchor", "middle")
		.attr("dy", "0.35em")
		.attr("x", function(d, i){ return rScale(maxValue * cfg.labelFactor) * Math.cos(angleSlice*i - Math.PI/2); })
		.attr("y", function(d, i){ return rScale(maxValue * cfg.labelFactor) * Math.sin(angleSlice*i - Math.PI/2); })
		.text(function(d){return d})
		.call(wrap, cfg.wrapWidth);

```

### Draw the radar chart blobs  

```javascript

//The radial line function
	var radarLine = d3.svg.line.radial()
		.interpolate("linear-closed")
		.radius(function(d) { return rScale(d.value); })
		.angle(function(d,i) {	return i*angleSlice; });
		
	if(cfg.roundStrokes) {
		radarLine.interpolate("cardinal-closed");
	}
				
	//Create a wrapper for the blobs	
	var blobWrapper = g.selectAll(".radarWrapper")
		.data(data)
		.enter().append("g")
		.attr("class", "radarWrapper");
			
	//Append the backgrounds	
	blobWrapper
		.append("path")
		.attr("class", "radarArea")
		.attr("d", function(d,i) { return radarLine(d); })
		.style("fill", function(d,i) { return cfg.color(i); })
		.style("fill-opacity", cfg.opacityArea)
		.on('mouseover', function (d,i){
			//Dim all blobs
			d3.selectAll(".radarArea")
				.transition().duration(200)
				.style("fill-opacity", 0.1); 
			//Bring back the hovered over blob
			d3.select(this)
				.transition().duration(200)
				.style("fill-opacity", 0.7);	
		})
		.on('mouseout', function(){
			//Bring back all blobs
			d3.selectAll(".radarArea")
				.transition().duration(200)
				.style("fill-opacity", cfg.opacityArea);
		});
		
	//Create the outlines	
	blobWrapper.append("path")
		.attr("class", "radarStroke")
		.attr("d", function(d,i) { return radarLine(d); })
		.style("stroke-width", cfg.strokeWidth + "px")
		.style("stroke", function(d,i) { return cfg.color(i); })
		.style("fill", "none")
		.style("filter" , "url(#glow)");		
	
	//Append the circles
	blobWrapper.selectAll(".radarCircle")
		.data(function(d,i) { return d; })
		.enter().append("circle")
		.attr("class", "radarCircle")
		.attr("r", cfg.dotRadius)
		.attr("cx", function(d,i){ return rScale(d.value) * Math.cos(angleSlice*i - Math.PI/2); })
		.attr("cy", function(d,i){ return rScale(d.value) * Math.sin(angleSlice*i - Math.PI/2); })
		.style("fill", function(d,i,j) { return cfg.color(j); })
		.style("fill-opacity", 0.8);

```

### Append invisible circles for tooltip

```javascript

//Wrapper for the invisible circles on top
	var blobCircleWrapper = g.selectAll(".radarCircleWrapper")
		.data(data)
		.enter().append("g")
		.attr("class", "radarCircleWrapper");
		
	//Append a set of invisible circles on top for the mouseover pop-up
	blobCircleWrapper.selectAll(".radarInvisibleCircle")
		.data(function(d,i) { return d; })
		.enter().append("circle")
		.attr("class", "radarInvisibleCircle")
		.attr("r", cfg.dotRadius*1.5)
		.attr("cx", function(d,i){ return rScale(d.value) * Math.cos(angleSlice*i - Math.PI/2); })
		.attr("cy", function(d,i){ return rScale(d.value) * Math.sin(angleSlice*i - Math.PI/2); })
		.style("fill", "none")
		.style("pointer-events", "all")
		.on("mouseover", function(d,i) {
			newX =  parseFloat(d3.select(this).attr('cx')) - 10;
			newY =  parseFloat(d3.select(this).attr('cy')) - 10;
					
			tooltip
				.attr('x', newX)
				.attr('y', newY)
				.text(Format(d.value))
				.transition().duration(200)
				.style('opacity', 1);
		})
		.on("mouseout", function(){
			tooltip.transition().duration(200)
				.style("opacity", 0);
		});
		
	//Set up the small tooltip for when you hover over a circle
	var tooltip = g.append("text")
		.attr("class", "tooltip")
		.style("opacity", 0);

```

### Helper Function

```javascript

function wrap(text, width) {
	  text.each(function() {
		var text = d3.select(this),
			words = text.text().split(/\s+/).reverse(),
			word,
			line = [],
			lineNumber = 0,
			lineHeight = 1.4, // ems
			y = text.attr("y"),
			x = text.attr("x"),
			dy = parseFloat(text.attr("dy")),
			tspan = text.text(null).append("tspan").attr("x", x).attr("y", y).attr("dy", dy + "em");
			
		while (word = words.pop()) {
		  line.push(word);
		  tspan.text(line.join(" "));
		  if (tspan.node().getComputedTextLength() > width) {
			line.pop();
			tspan.text(line.join(" "));
			line = [word];
			tspan = text.append("tspan").attr("x", x).attr("y", y).attr("dy", ++lineNumber * lineHeight + dy + "em").text(word);
		  }
		}
	  });
	}

```

### Code that works with the library in ```main.js```

This is the code that I needed to load in my data. When I had cleaned my query data I needed to assign cleanData to the variable ```data```. When I did this I finally got my results on the page and found out that this chart wasn't the right chart for my cleanedData.


```javascript

const data = cleanData;
// console.log('data', data)
		
		
const margin = {top: 100, right: 100, bottom: 100, left: 100},
	width = Math.min(700, window.innerWidth - 10) - margin.left - margin.right,
	height = Math.min(width, window.innerHeight - margin.top - margin.bottom - 20);
		
const color = d3.scale.ordinal()
	.range(['#EDC951','#CC333F','#00A0B0', '#002533', '#4D5B23']);
		
const radarChartOptions = {
	w: width,
	h: height,
	margin: margin,
	maxValue: 0.5,
	levels: 7,
	color: color
};
//Call function to draw the Radar chart
radarChart('.radarChart', data, radarChartOptions);
})

```