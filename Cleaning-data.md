# **SPARQL** data queries

I had to make multiple queries to get the exact data that I needed for my concept. My idea was to clean the query data in javascript and add the results all back together so I can use it for the D3 library. I tried to get it all into one query with SparQL, but after a while Ivo told me it is not possible to get the exact data I need.

The first query I made was the one where I asked for all the continents that are available in the database. When this query runs it will show every continent that is available in the collection database. In javascript I want to clean this up to get only the five continents that I explained in my concept because most of the objects are Scattered in these.

<img width="1152" alt="Schermafdruk 2019-11-08 11 09 13" src="https://user-images.githubusercontent.com/40355914/68468585-9aee4a80-0218-11ea-90b6-bc101d0608bc.png">

<details>

```

SELECT ?continent  WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?continent .
}

```

</details>

After this query I needed to get all the main categories that are available in the database. For this I used the thesaurus [Functionele Category](https://hdl.handle.net/20.500.11840/termmaster2802) and get all the narrower tags of this.

<img width="1151" alt="Schermafdruk 2019-11-08 11 18 12" src="https://user-images.githubusercontent.com/40355914/68468972-7646a280-0219-11ea-927f-6d9f3f5aa98c.png">

<details>

```

SELECT ?categoryName ?mainCategory  WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?mainCategory .
  ?mainCategory skos:prefLabel ?categoryName .
}

```

</details>

For my concept I need to get a count of all the objects that are linked to the continent and in that continent to the main category. At first this wasn't possible because you can't count up every sub/sub sub category to the main category in SparQL. But what worked out for me was getting the objects of all main categories and sub/ sub-sub categories. 

<img width="1154" alt="Schermafdruk 2019-11-08 11 26 15" src="https://user-images.githubusercontent.com/40355914/68469502-975bc300-021a-11ea-8095-39bbacaa6e61.png">

<details>

```

SELECT ?categoryName (COUNT(?category) AS ?categoryAmount) WHERE {
  
       <https://hdl.handle.net/20.500.11840/termmaster3> skos:narrower* ?continent .
  	   ?obj dct:spatial ?continent .
  
  	   <https://hdl.handle.net/20.500.11840/termmaster2803> skos:narrower* ?category .
       ?obj edm:isRelatedTo ?category .
  	   ?category skos:prefLabel ?categoryName .
  	   
} GROUP BY ?categoryName


```

</details>

In the query above I made it so that I only get one main category and all the sub categories of this collection *(jacht, visserij, voedselgaring)*. In javascript I want to use template literals and loops to get all the categories and link them to the continents. This will be further explained in by the subject **Functional Programming**

# Functional programming process 

At first I created the map structure of my project and looked into functional programming with a simple but good article that goes in on the basics of this [Ali Spittel](https://www.sitepoint.com/what-is-functional-programming/). She mainly talks about the Core Principles of Functional Programming and gives little examples with this.

**- [x] Create a JS file and put every query into a variable**
**- [x] Re-build my old fetch function to an async function**
**- [x] Making use of IIFE for testing**
**- [x] Creating a clean up function that cleans my rawData *(Foreach, Reduce)***
**- [x] Testing the cleanUp function**
**- [x] Creating a function that counts up the objects to one integer.**
**- [x] Testing the countUp function**
**- [x] Adding if statement to turn string into integer when datatype is integer.**
**- [x] Checking results**
**- [x] Trying to get this working to get all my results and link them to each other(Foreach)**
**- [ ] *Loading...***

I created my main.js file and assigned my queries and endpoint to a variable so that I can use them later in my code.

```javascript

// Const variable with the API endpoint in it.
const url = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-33/sparql';

// Const variable with a query from sparQL in it.
const query = `
		PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
		PREFIX dc: <http://purl.org/dc/elements/1.1/>
		PREFIX dct: <http://purl.org/dc/terms/>
		PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
		PREFIX edm: <http://www.europeana.eu/schemas/edm/>
		PREFIX foaf: <http://xmlns.com/foaf/0.1/>

		SELECT ?superCategory  WHERE {
				<https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?superCategory .
		}`;

```

I took my code fetch code from frontend-applications and tried to get it to work in this project. I found out that whenever I tried to recieve the data I was getting a pending response and I did not know how to work around this.

```javascript

function runQuery(url, query){
	return fetch(url+'?query='+ encodeURIComponent(query) +'&format=json')
		.then(res => res.json()) 
		.then(json => {
			return json.results.bindings;
		});
	}

```

I needed to work around this and started converting my query into a **async await** function. On this way my code was more readable and [Thijs Spijker](https://github.com/iSirThijs) Explained that I could use IIFE to Immediately Invoked Function Expression. (Runs as soon as it is defined). 

```javascript

(async () => {
	// makes variables with rawData results of continent and categories
	let rawCategoryResults = await runQuery(url,query);
	let rawContinentResults = await runQuery(url,query2);
})();

// This async function will get all the data out of the database.
async function runQuery(url, query){
	// This will fetch the URL/Query and get the json data and put it in a response
	let response = await fetch(url+'?query='+ encodeURIComponent(query) +'&format=json');
	// when the response happened it will get turned to json and put in another variable
	let json = await response.json();
	// Here you return the rawData so it can be used out of the async function.
	return json.results.bindings;
}

```

It isn't possible to invoke an async function on top level code and await can't be used inside a normal function. This is mainly to test if my functions are working. When I have written down all my functions and I have cleaned my data on the exact way I want it, I want to rewrite this and make it a normal Async function instead of a IIFE.

Results:
<details>

<img width="717" alt="Schermafdruk 2019-11-08 12 33 05" src="https://user-images.githubusercontent.com/40355914/68473699-f2de7e80-0223-11ea-9f85-f97752c00a25.png">
<img width="648" alt="Schermafdruk 2019-11-08 12 33 16" src="https://user-images.githubusercontent.com/40355914/68473702-f4a84200-0223-11ea-82bc-a120e9419eff.png">

</details>

Now I needed to clean up my data so I would get an array full with every URI of the continents and the main categories. So I needed to make a clean up function for this. At first I started to make a foreach that went through the rawData. The foreach did not work as I wanted it to work.

```javascript

	// let cleanResults = []
	// rawResults.forEach(function (rawResult) {
	// 	for(let key in rawResult) {
	// 		cleanResults.push(rawResult[key].value);
	// 	}	
	// 	// console.log(rawResults[0].categoryName.value, index);
	// });

	// return cleanResults;

```

So when this did not work how I wanted it too. I found out Reduce did exactly what I needed. This method executes a reducer function on every element of the array and resulting in a single output value. As initialValue I added an empty array that will get filled with all the cleaned values out of the rawData.

```javascript

// This function will clean up the rawData results.
function cleanData(rawResults) {
	// Using the reduces function to go through every result of the rawData. and make a new 
	// array of it.
	return rawResults.reduce((cleanResults, rawResult) => {
		// looping through key of the results
		for(let key in rawResult) {
			// if the datatype is an integer it will use a parseInt to make the value a real
			// Integer. and after that pushes it to cleanResults.
			if (rawResult[key].datatype === "http://www.w3.org/2001/XMLSchema#integer") {
				let parsed = parseInt(rawResult[key].value, 10);
				cleanResults.push(parsed);
			// Pushes the results into cleanResults
			} else cleanResults.push(rawResult[key].value);
		}
		// return results so it can be used outside the function
		return cleanResults;	
	// initial value (array with all the new data)
	},[]); 

```
<details>

<img width="823" alt="Schermafdruk 2019-11-08 12 58 17" src="https://user-images.githubusercontent.com/40355914/68475088-7352ae80-0227-11ea-99e0-04712144f929.png">

</details>

This function takes every key in the object and of this key it will put the value into a new array (cleanResults). This function can be Re-used on every query that I have, but I also needed to build in a if statement in the for loop. I will get back on this later in the progress when I am starting to count up all the category objects.

I wanted to look if it was possible to count up all the objects to a total value for this I made another Reducer function and used the example on the reducer MDN page where they use a reducer function to count up different value in an array. Because I already made this it went pretty easy and had no problems except it only made an array and not a integer.

```javascript

// Function that counts up all the sub category objects and gives back one total number
function countCategoryResults(results) {
	// Reduce with an accumulator and the current The returned value will 
	// be in current and it will get count up by the totalObject, like a foreach
	return results.reduce((totalObjects, currentObjects) => {
		// returns totalObject add up by currentObjects
		return totalObjects + currentObjects;
	});
}

```

Also added the last query that I made where I count every object in different categories.

<details> 

```
SELECT (COUNT(?category) AS ?categoryAmount) WHERE {
  
       <https://hdl.handle.net/20.500.11840/termmaster3> skos:narrower* ?continent .
  	   ?obj dct:spatial ?continent .
  
  	   <https://hdl.handle.net/20.500.11840/termmaster2803> skos:narrower* ?category .
       ?obj edm:isRelatedTo ?category .
  	   ?category skos:prefLabel ?categoryName .
  	   
} GROUP BY ?categoryName
```


</details>

I needed to turn the string into an integer with ```parseInt``` and this is where I used the if statement in cleaningData code. It checks if there is a ```key.value``` with datatype and then if it sees that there is an integer in this datatype it changes it into a integer instead of a string and then adds it into a new array. When this is done the countUp function will run over this and add up every integer in this array and make a final value and show this.

<img width="537" alt="Schermafdruk 2019-11-08 13 21 59" src="https://user-images.githubusercontent.com/40355914/68476368-c5490380-022a-11ea-8ea4-d905bdc015d2.png">

After doing this I want to loop through a query and show all the link all the value to each other. I was trying to do this with ```template literals``` [Thijs Spijker](https://github.com/iSirThijs) showed me how this worked and how I could use this. At first I needed to make a foreach that looped trough the continents and inside this another ```foreach``` that looped through every category.

```javascript

// foreach that loops over all the cleaned continent results
	cleanedContinentResults.forEach(async continentUri => {
		// foreach that loops over all the cleaned category results
		cleanedCategories.forEach(async categoryUri => {
			// Using template literals to put the results of the foreach into the query
			let catQuery = `
				PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
				PREFIX dc: <http://purl.org/dc/elements/1.1/>
				PREFIX dct: <http://purl.org/dc/terms/>
				PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
				PREFIX edm: <http://www.europeana.eu/schemas/edm/>
				PREFIX foaf: <http://xmlns.com/foaf/0.1/>
	
				SELECT (COUNT(?category) AS ?categoryAmount) WHERE {
					
					<${continentUri}> skos:narrower* ?continent .
						?obj dct:spatial ?continent .
	
					<${categoryUri}> skos:narrower* ?category .
						?obj edm:isRelatedTo ?category .
						?category skos:prefLabel ?categoryName .
					
			} GROUP BY ?categoryName`;
			// Variable with the results of the query that I made with the template literals
			let catResults = await runQuery(url, catQuery );
			// Cleaning the catQuery with my cleaning function
			let cleanResult = cleanData(catResults);
                        console.log(cleanResult);
		});
	});

```

![QueryResult](https://media.giphy.com/media/lQONcMa3ksE9so85T0/giphy.gif)

When I am running this code it returns everything in the console, even empty arrays. I want to clean this up with an if statement so that I get a better overview of the data that I am getting in return. 

I wanted to filter all the empty arrays out of this clean result. I did this with an if statement that only shows the arrays with more than one value in it. It is still not perfect but it is a big step. After that made a string with template literals in it to give a overview for what I have right now.

```javascript

if (cleanResult.length > 0) {
	let finalCatResult = countCategoryResults(cleanResult);
	// Presentation of what I have right now. with template literals.
	console.log(`Continent ${continentUri} has ${finalCatResult} in categorie ${categoryUri}`);
}

```

![BetterQuery](https://media.giphy.com/media/jskO5XiIy71SG5YVqI/giphy.gif)

When I got the results in the gif above here, I needed to convert everything that I had done with an ```IIFE``` to a ```.then``` chain and work with promises and asynchronous functions. This was pretty new for me and I did not know anything about it. [Thijs Spijker](https://github.com/iSirThijs) showed me how all of this worked and showed me examples. 

<img width="501" alt="Schermafdruk 2019-11-12 12 36 06" src="https://user-images.githubusercontent.com/40355914/68796924-ea3add80-0653-11ea-9971-3614efb79324.png">

This is how I started I read my ```IIFE``` from top to bottom and tried to figure out how I needed to make my ```.then``` chain. I could just re-use my old functions and if I needed new ones I would make them. I needed to refurb my ```getCategories``` function into a promise. What I did before this was just calling the query in a global variable but now I made it like this so it waits till the function gets called and then it returns a promise.

<img width="790" alt="Schermafdruk 2019-11-12 12 35 15" src="https://user-images.githubusercontent.com/40355914/68797899-b3fe5d80-0655-11ea-8761-a8676e8587da.png">


In the bottom of the function I made another ```.then``` chain. I am running the ```cleanData``` over this query and after this I am running my new function ```combineContinentWithCategory``` when that function is done running it automatically resolves the ```promise``` and goes back to the main ```.then``` chain.

<img width="564" alt="Schermafdruk 2019-11-12 12 34 57" src="https://user-images.githubusercontent.com/40355914/68798253-5b7b9000-0656-11ea-8fde-efabab6a0557.png">

In this function I am combining the ```uri``` from continent with the ```uri``` from the main categories. This is how I wanted to start structuring my data. But when I wanted to figure out how I can count up the ```objects``` and add the results to this data structure as well I got stuck.

<img width="594" alt="Schermafdruk 2019-11-12 12 35 37" src="https://user-images.githubusercontent.com/40355914/68800977-65ec5880-065b-11ea-8ac5-a77971d8987d.png">

<img width="440" alt="Schermafdruk 2019-11-12 12 35 50" src="https://user-images.githubusercontent.com/40355914/68800986-68e74900-065b-11ea-9c22-d78e3ee7f3d5.png">

This is what I got as results from combining the Uri's I wanted to leave this for what it was now. This was because I did not know how to go further on this. I started working on how to fix up that I one big array with only ```integers``` for this I made another function with a promise inside this.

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

What I need to do now is add it in the data structure that I want to create. I asked my teacher how I could do this and he explained me with an example how my data structure needs to look.

<img width="317" alt="Schermafdruk 2019-11-13 21 41 13" src="https://user-images.githubusercontent.com/40355914/68804370-deeeae80-0661-11ea-8c3a-d4da9a40f183.png">

This is going to be the last steps that I need to take. After that I also need to look into ```d3.js``` if they have a ```format``` that calculates percentage other ways I need to make a function for that as well.

