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

I created my main.js file and the first task I gave myself was 


[Thijs Spijker](https://github.com/iSirThijs) Explained that I could use IIFE to Immediately Invoked Function Expression. (Runs as soon as it is defined)

