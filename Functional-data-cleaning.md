# Functional programming process 

At first I created the map structure of my project and looked into functional programming with a simple but good article that goes in on the basics of this [Ali Spittel](https://www.sitepoint.com/what-is-functional-programming/). She mainly talks about the Core Principles of Functional Programming and gives little examples with this.

I needed to work with a ```.then``` chain so that I could make use of async functions and could get rid of the ```IIFE```. This was pretty new for me and I did not know anything about it. [Thijs Spijker](https://github.com/iSirThijs) showed me how all of this worked and showed me examples. Making use of promise chaining would also improve the readability of my code. I started trying to get the ```.then``` working in my code and understand how it all worked and what I could do with it. My final ```.then``` chain will look as following:

- [ ] **.then** => Getting rid of the ```IIFE``` and changing it into an ```.then``` chain
- [ ] **.then** => RunQuery Fetch function for getting data from API
- [ ] **.then** => Cleaning the rawContinent data
- [ ] **.then** => Creating a mainData array with a object inside of it
- [ ] **.then** => Adding all the category Uri's to mainData
- [ ] **.then** => Making an object of the category array
- [ ] **.then** => Promise chain of looping through query 50+ time (Array with objectCount)
- [ ] **.then** => adding up every objectCount array together from one category
- [ ] **.then** => Making global objectCount of every continent
- [ ] **.then** => Calculating the percentage of every category in a continent.
- [ ] **.then** => Sending it to D3.js

### Getting rid of the ```IIFE``` and changing it into an ```.then``` chain

This is how I started I read my ```IIFE``` from top to bottom and tried to figure out how I needed to make my ```.then``` chain. The ```IIFE``` was just for the time being a good way to get results in the browser console. But for now I need to rebuild it. This will make my code much more readable if someone is looking into it and I can explain it way easier step-by-step. 

The idea is that the result is passed through the chain of ```.then``` handlers.

1. The initial promise resolves in 1 second ```(*)```,
2. Then the ```.then``` handler is called ```(**)```.
3. The value that it returns is passed to the next ```.then``` handler ```(***)```
4. and so on..

**```IIFE```:** 

<details>

<img width="559" alt="Schermafdruk 2019-11-15 02 04 30" src="https://user-images.githubusercontent.com/40355914/68908658-46812880-074c-11ea-9c09-2da9c3a54227.png">

</details>

**```.then``` chain:** 

<details>

<img width="501" alt="Schermafdruk 2019-11-12 12 36 06" src="https://user-images.githubusercontent.com/40355914/68796924-ea3add80-0653-11ea-9971-3614efb79324.png">

</details>

**Final ```.then``` chain:** 

<details>

<img width="643" alt="Schermafdruk 2019-11-15 02 11 09" src="https://user-images.githubusercontent.com/40355914/68909011-3d448b80-074d-11ea-808d-354ff9ad0416.png">

</details>


### RunQuery Fetch function for getting data from API

I needed a ```fetch``` function that helped me get the data from the ```API```. I have done this in frontend applications as well, so I took that piece of code as an example and try to rebuild it into my functional programming project. I found out that whenever I tried to recieve the data I was getting a pending ```response``` and I did not know how to work around this. This was also when I found out I could use a ```IIFE```. This is also how I started my main ```.then``` chain you can just invoke the function and give the url and query as parameters.

**Old runQuery** 

<details>

```javascript

function runQuery(url, query){
	return fetch(url+'?query='+ encodeURIComponent(query) +'&format=json')
		.then(res => res.json()) 
		.then(json => {
			return json.results.bindings;
		});
	}

```

</details>

My new runQuery is an ```async``` function that can be re-used for the different queries I am using in my project. It fetches the url and the query and gets all the data in a ```response``` and turns it into a ```json``` file and saved this in the variable ```json```. At the end of this function it returns the results and when this happens the data can be used outside this function scope.

**New runQuery** 

<details>

```javascript

async function runQuery(url, query){
	let response = await fetch(url+'?query='+ encodeURIComponent(query) +'&format=json');
	let json = await response.json();
	return json.results.bindings;
}	

```

</details>

### Cleaning the rawContinent data

**Dirty data** 

<details>

<img width="648" alt="Schermafdruk 2019-11-08 12 33 16" src="https://user-images.githubusercontent.com/40355914/68926114-01c5b380-0785-11ea-9d68-aeeecafc6550.png">

</details>

The first step in my ```.then``` chain was to clean up the continent data that I recieved from my main query. So in my functions I needed one that cleans the ```API``` data and I needed this function needs to be dynamic so I could re-use it for all my other queries that I was going to use in this project. So I could just ```invoke``` the clean function and it would automatically clean the data for me. This will be done a couple times in my process.

**Old Cleaning function** 

<details>

```javascript

let cleanResults = []
        rawResults.forEach(function (rawResult) {
	for(let key in rawResult) {
	 	cleanResults.push(rawResult[key].value);
	}	
	console.log(rawResults[0].categoryName.value, index);
});

return cleanResults;

```

</details>

In my new cleaning function I also added that It would turn the objectCount into an ```integer``` when it hat the ```datatype``` of an ```integer```. So as results I would get an array with only integers and to get a total count of the objects I needed to ```invoke``` a function for this. This will be explained later in the process.

**New Cleaning Function** 

<details>

```javascript

function cleanData(rawResults) {
	return rawResults.reduce((cleanResults, rawResult) => {
		for(let key in rawResult) {
			if (rawResult[key].datatype === 'http://www.w3.org/2001/XMLSchema#integer') {
				let parsed = parseInt(rawResult[key].value, 10);
				cleanResults.push(parsed);
			} else cleanResults.push(rawResult[key].value);
		}
		return cleanResults;	
	},[]); 
	
}

```

</details>

### Creating a mainData array with a object inside of it

To load in my data to ```d3.js``` I need to get a certain data structure. I have written this structure down to get a good overview for myself and see how I need to build it. I am going to do this in ```.then``` steps and will explain them in this process.

**Data Structure Example**

<details>

<img width="317" alt="Schermafdruk 2019-11-13 21 41 13" src="https://user-images.githubusercontent.com/40355914/68804370-deeeae80-0661-11ea-8c3a-d4da9a40f183.png">

</details>

I started with creating this data structure with creating a variable ```mainData```. In this variable I am saving the results that I get from cleaning the continent query. I am using map to override the variable and give it an object ```{ Uri: Uri }```. This will post a list of the continent Uri and is the start of my data structure.

**Mapping object into mainData**

<details>

```javascript

.then((mainData) => mainData.map(uri => {
	return {uri: uri}
}))

```

This function will map over mainData and will returns an object with the five Uri urls in it. This is how it looks like before the function invokes:

<img width="409" alt="Schermafdruk 2019-11-15 09 54 37" src="https://user-images.githubusercontent.com/40355914/68930109-f925ab00-078d-11ea-9f62-3b6fe75962a7.png">

And this is after: 

<img width="430" alt="Schermafdruk 2019-11-15 09 59 20" src="https://user-images.githubusercontent.com/40355914/68930437-ac8e9f80-078e-11ea-8106-1cc8477a08b8.png">

</details>

### Adding all the category Uri's to mainData

As the next ```.then``` step I want to create a category array in every continent with all the main category ```Uri``` links. To do this I needed to make a function that runs the query to get this data and then invoke it in the ```.then```

**getCategorie Function**

<details>

```javascript

function getCategories() {
	return new Promise(async(resolve) => {
		const categoryQuery = `
		PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
		PREFIX dc: <http://purl.org/dc/elements/1.1/>
		PREFIX dct: <http://purl.org/dc/terms/>
		PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
		PREFIX edm: <http://www.europeana.eu/schemas/edm/>
		PREFIX foaf: <http://xmlns.com/foaf/0.1/>

		SELECT ?superCategory  WHERE {
				<https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?superCategory .
		}`;

		runQuery(url, categoryQuery)
			.then((rawCategoryData) => cleanData(rawCategoryData))
			// .then((cleanCategoryData => combineContinentWithCategory(continentUriArray, cleanCategoryData)))
			.then((cleanResults) => resolve(cleanResults));
	});
}

```

I am making use of a promise within this function so that I can return the ```.then``` chain out of this function when the promise is done. So when the query runs and the data is cleaned it will resolve it into the global scope so that I can invoke this function at the top ```.then``` chain. 

</details>

I am making an async ```.then``` where I am invoking the ```getCaregories()``` with an ```await``` so it waits till the query data is returned in the global scope and then it will put the data into the ```catArray``` variable. It will then map over mainData and makes key categories in continent and put in the value of ```catArray``` and after that it will return the ```object``` (continent).

```javascript

.then(async (mainData) => {
	let catArray = await getCategories();

	return mainData.map((continent) => {
		continent.categories = catArray;
		return continent;
	});
})

```
**Old code**

<details>

<img width="790" alt="Schermafdruk 2019-11-12 12 35 15" src="https://user-images.githubusercontent.com/40355914/68797899-b3fe5d80-0655-11ea-8761-a8676e8587da.png">


In the bottom of the function I made another ```.then``` chain. I am running the ```cleanData``` over this query and after this I am running my new function ```combineContinentWithCategory``` when that function is done running it automatically resolves the ```promise``` and goes back to the main ```.then``` chain.

<img width="564" alt="Schermafdruk 2019-11-12 12 34 57" src="https://user-images.githubusercontent.com/40355914/68798253-5b7b9000-0656-11ea-8fde-efabab6a0557.png">

In this function I am combining the ```uri``` from continent with the ```uri``` from the main categories. This is how I wanted to start structuring my data. But when I wanted to figure out how I can count up the ```objects``` and add the results to this data structure as well I got stuck.

<img width="594" alt="Schermafdruk 2019-11-12 12 35 37" src="https://user-images.githubusercontent.com/40355914/68800977-65ec5880-065b-11ea-8ac5-a77971d8987d.png">

<img width="440" alt="Schermafdruk 2019-11-12 12 35 50" src="https://user-images.githubusercontent.com/40355914/68800986-68e74900-065b-11ea-9c22-d78e3ee7f3d5.png">

This is what I got as results from combining the Uri's I wanted to leave this for what it was now. This was because I did not know how to go further on this. I started working on how to fix up that I one big array with only ```integers``` for this I made another function with a promise inside this.

</details>

**Results after new code**

<details>

This is how the ```catArray``` looks 

<img width="423" alt="Schermafdruk 2019-11-15 10 31 06" src="https://user-images.githubusercontent.com/40355914/68932814-a8b14c00-0793-11ea-91b2-7e710f3a339e.png">

And this is after the function runs

<img width="431" alt="Schermafdruk 2019-11-15 10 33 09" src="https://user-images.githubusercontent.com/40355914/68932819-ab13a600-0793-11ea-84d1-83d60192538d.png">

</details>

### Making an object of the category array

Now that I have an array in continents with all the Uri urls I need to convert this to a Object with the next ```.then``` This is exact the same as I have done when I turned the continent Uri urls into an object. Only the categories array is nested into continent so I need to use map two times to get into the categories.

```javascript

.then((mainData)=> mainData.map(continent => {
	continent.categories = continent.categories.map(uri => {
		return {uri: uri};
	}); 
	return continent;
}))

```

<details>

This is how the data in categories looks when this ```.then``` has not run yet.

<img width="431" alt="Schermafdruk 2019-11-15 10 33 09" src="https://user-images.githubusercontent.com/40355914/68932819-ab13a600-0793-11ea-84d1-83d60192538d.png">

And this is after the ```.then``` runs

<img width="428" alt="Schermafdruk 2019-11-15 10 38 28" src="https://user-images.githubusercontent.com/40355914/68933112-473dad00-0794-11ea-93e1-6cd10adb5fc9.png">

</details>

### Promise chain of looping through query 50+ time (Array with objectCount)

### adding up every objectCount array together from one category

### Making global objectCount of every continent

### Calculating the percentage of every category in a continent.

### Sending it to D3.js



<img width="762" alt="Schermafdruk 2019-11-12 14 28 20" src="https://user-images.githubusercontent.com/40355914/68802413-2d01b300-065e-11ea-9e8c-0028781e4037.png">

This function is getting a count of the objects that are in the main category and the sub/sub-sub categories. And again I am using a ```.then``` chain in this function to clean the data and look if it is from the datatype ```integer``` and if that is ```true``` it will use ```parseInt``` to turn it into an real integer.

When this function is ```invoked``` it will return different arrays with only integers in it. I want to count up all of this to make only one value. And then I want to add this to the category uri. 

In this function I need to loop trough every continent and in every continent I need to foreach through every category. So I can get all the objects from every category as result. I am doing this with this piece of code:

<img width="517" alt="Schermafdruk 2019-11-13 22 12 34" src="https://user-images.githubusercontent.com/40355914/68804850-f9755780-0662-11ea-8483-7fc42bebaa64.png">

I am also making a ```promise.all``` that is going to wait till the for..in and the foreach is done running and after that it will put the results into a new array ```promises```. Over this data I am using the count up function that I made and will explain a bit further in the process.

<img width="1407" alt="Schermafdruk 2019-11-13 13 39 37" src="https://user-images.githubusercontent.com/40355914/68804076-40fae400-0661-11ea-954a-70e29dbd937a.png">

The bottom five arrays with the numbers are the total count of every category in every continent. I am doing this through a map and reduce function. 

<img width="346" alt="Schermafdruk 2019-11-13 22 04 13" src="https://user-images.githubusercontent.com/40355914/68804229-8d462400-0661-11ea-8b1a-ff33fa084287.png">

This is the function that I am using to count up all the objects in the different categories and put them in one value.

This is going to be the last steps that I need to take. After that I also need to look into ```d3.js``` if they have a ```format``` that calculates percentage other ways I need to make a function for that as well.

