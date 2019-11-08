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

- [x] Create a JS file and put every query into a variable
- [x] Re-build my old fetch function to an async function
- [x] Making use of IIFE for testing
- [x] Creating a clean up function that cleans my rawData *(Foreach, Reduce)*
- [x] Testing the cleanUp function
- [x] Creating a function that counts up the objects to one integer.
- [x] Testing the countUp function
- [x] Adding if statement to turn string into integer when datatype is integer.
- [x] Checking results
- [x] Trying to get this working to get all my results and link them to each other(Foreach)
- [ ] *Loading...*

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

