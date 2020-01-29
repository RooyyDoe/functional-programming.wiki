During the functional programming course we have to make a data visualization of the NMVW collection. To do this we must use the D3.js library. I will be using and remaking a existing data visualization that is made and owned by [Nadieh Bremer](https://bl.ocks.org/nbremer)

Also look at my D3.js [code breakdown](https://github.com/RooyyDoe/functional-programming/wiki/D3-code-breakdown)

### Nadieh Bremer (radarChart)

I am using the library that Nadieh Bremer made for a [radarChar](http://bl.ocks.org/nbremer/21746a9668ffdf6d8242). I want to strip down this library and figure out how every part works and try to adjust it to make it my own. Every part of the code will be explained in this documentation and I also will show the changes that I have made in the code of Nadieh Bremer.

### radarChart data format

In my `cleaningFunctions` I am cleaning the data so that it can be used in d3. At first I am making a object to get all the continent and category Uri's after this I am getting the total items of every category in the continents and then I'll count them and get the percentage of it. When the data went through all the cleaning functions the data would look like this:

`{ Axis: categories.name, percentage: categories.percentage}`

The `radarChart` needs a certain format data, if it receives a different format, the library code no longer works and no visualization can be made. The library expects a code format that looks like this:

```javascript

  var data = [
    [//iPhone
    {axis:"Battery Life",value:0.22},
    {axis:"Brand",value:0.28},
    {axis:"Contract Cost",value:0.29},
    {axis:"Design And Quality",value:0.17},
    {axis:"Have Internet Connectivity",value:0.22},
    {axis:"Large Screen",value:0.02},
    {axis:"Price Of Device",value:0.21},
    {axis:"To Be A Smartphone",value:0.50}			
    ],[//Samsung
    {axis:"Battery Life",value:0.27},
    {axis:"Brand",value:0.16},
    {axis:"Contract Cost",value:0.35},
    {axis:"Design And Quality",value:0.13},
    {axis:"Have Internet Connectivity",value:0.20},
    {axis:"Large Screen",value:0.13},
    {axis:"Price Of Device",value:0.35},
    {axis:"To Be A Smartphone",value:0.38}
    ],[//Nokia Smartphone
    {axis:"Battery Life",value:0.26},
    {axis:"Brand",value:0.10},
    {axis:"Contract Cost",value:0.30},
    {axis:"Design And Quality",value:0.14},
    {axis:"Have Internet Connectivity",value:0.22},
    {axis:"Large Screen",value:0.04},
    {axis:"Price Of Device",value:0.41},
    {axis:"To Be A Smartphone",value:0.30}
    ]
  ];

```

As the code above here you need to have one main `array` with objects into it. This can also be only one object but in my case I will have five different objects in this `array`. As you see it needs two values inside the object the `name` and `value` this is the percentage I have calculated with my code.

After all the cleaning functions have cleaned en transformed the data it will most likely look like this:

<img width="653" alt="Schermafdruk 2020-01-29 12 17 18" src="https://user-images.githubusercontent.com/40355914/73352406-557a7000-4291-11ea-959d-ebb37ccfa940.png">


### Insert data into `D3.js`

### Changes in the code of Nadieh Bremer