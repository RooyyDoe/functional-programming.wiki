# How did make my code more readable

At first I needed to clean my `.then` chain. So that my code would be more readable when somebody else is going through it. In the old version all my functions where standing in the `.then` chain and I had no more time to get them separated before the end of the assignment. Now that I am using ES6 Modules it is way easier for me to structure the code in separate files and be more consistent with this. This also makes my code look a lot cleaner than it did before.

**Resit Assignments:**
* Cleaning the `.then` chain
* Add ES6 modules into my project
* Making the code more consistent (ES6)
* Creating better function names
* Style the visualization like the design

## `.then` chain

In my old file I made every function inside the `.then` chain because I thought it was easier to read back what I did in my code and had no idea how to make it look better. After the assignment the teacher told me that it was better to use ES6 Modules to separate the code into more files. It indeed changed a lot if you compare my old and new `.then` chain. The chain is now also way more readable than it was when I had all my functions into it.

The old `.then` chain:

<details>

```javascript
runQuery(url, ContinentQuery)
	.then((rawContinent) => cleanData(rawContinent))
	.then((filteringEmptyData) => filterEmptyResults(filteringEmptyData)) // optional
	.then((mainData) => mainData.map(uri => {
		return {uri: uri}
	}))
	.then(async (mainData) => {
		let catArray = await getCategories();

		return mainData.map((continent) => {
			continent.categories = catArray;
			return continent;
		});
	})
	.then((mainData)=> mainData.map(continent => {

		continent.categories = continent.categories.map(uri => {
			return {uri: uri};
		}); 
		return continent;
	}))
	// Calls anonymous async function
	.then(async (mainData) => { 
		// maps over continent of mainData and puts this in a variable
		let mainDataPromiseArray = mainData.map(async continent => { 
			// maps over continent.categories and puts this in a variable
			let categoriesPromiseArray = continent.categories.map(async categorie => { 
				// Invokes getCountOfCategory() and put all the results in count.
				let count = await getCountOfCategory(continent.uri, categorie.uri);
				// Returns two objects into continent.categories 
				// This will happen when the Promise.all has all the promises and
				// the override of continent.categories has happend.
				return {
					uri: categorie.uri,
					count: count
				};
	
			});
			// waits till all the promises are done and then puts them in a variable newCategories
			let newCategories = await Promise.all(categoriesPromiseArray);
			// Overrides continent.categories with the promises
			continent.categories = newCategories;
			// returns object
			return continent;
		});
		// waits till all the promises are done after the ones of categories and then puts them in newContinents
		let newContinents = await Promise.all(mainDataPromiseArray);
		// This is getting returned and there will be a list of arrays in the continent.array
		return newContinents;
		// After this I am going to make a object of the array.
	})
	.then((mainData) => mainData.map(continent => {
		continent.categories = continent.categories.map(category => {
			category.count = countCategoryResults(category.count);
			return category;
		}); 
		return continent;
	}))
	.then((mainData) => mainData.map(continent => {
		let sum = 0;
		for (let i = 0; i < continent.categories.length; i++) {
			sum = continent.categories[i].count + sum;

		}
		return {
			categories: continent.categories,
			uri: continent.uri,
			count: sum
		};
	}))
	.then((mainData) => mainData.map(continent => {
		for (let i = 0; i < continent.categories.length; i++) {
			continent.categories[i].percentage = continent.categories[i].count / continent.count;
		}	
		continent.categories = continent.categories.map(categories => {
			return {
				uri: categories.uri,
				count: categories.count,
				percentage: categories.percentage
			};
		
		});
		return continent;
	}))
	.then((mainData) => mainData.map(continent => {
		const newArray = [];
		continent.categories = continent.categories.map(categories => {
			let obj = {
				axis: categories.uri,
				value: categories.percentage
			};
			newArray.push(obj); 
		});
		return newArray;	
	}))
	// .then((mainData)=> console.log(mainData))
	.then((cleanData) => {
		// console.log('ik wil dit zien', cleanData)
		// const data = [cleanData];
		const data = cleanData;
		console.log('data', data)
		
		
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
	});
```

</details>

New `.then` chain:

<details>

```javascript
getData(ContinentQuery)
	.then((rawContinent) => clean.cleanData(rawContinent))
	.then((filteringEmptyData) => clean.filterEmptyResults(filteringEmptyData)) // optional
	.then((continentData) => clean.structureContinents(continentData))
	.then((allCategoryData) => clean.insertCategories(allCategoryData))
	.then((objectCount) => clean.amountOfObjects(objectCount))
	.then((objects) => clean.objectCount(objects))
	.then((totalObjects) => clean.totalObjects(totalObjects))
	.then((percentageOfCount) => clean.calcPercentage(percentageOfCount))
	.then((data) => clean.cleanedData(data))
	.then((cleanData) => {
		// console.log('ik wil dit zien', cleanData)
		// const data = [cleanData];
		const data = cleanData;
		console.log('data', data)
		
		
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
	});
```

</details>

### Working off

- [ ] **.then(RawContinent)** => Cleans the `RawContinents` data and puts it into an `array[]`
- [ ] **.then(filteringEmptyData)** => Removes the continents that have no items.
- [ ] **.then(ContinentData)** => The start of structuring a new `object` (mainData)
- [ ] **.then(allCategoryData)** => Getting all the `mainCategories` and add them to the new `object`
- [ ] **.then(objectCount)** => Getting the total `count` of the items out of every category
- [ ] **.then(objects)** => Adding the `items` count to every category in the new `object`
- [ ] **.then(totalObjects)** => Calculating how much items there are in every continent and add them to the new `object`
- [ ] **.then(percentageOfCount)** => Calculating how much percentage each category is of the `totalObjects`
- [ ] **.then(data)** => Making the data perfect for `D3.js`
- [ ] **.then(cleanData)** => Sending the data to `D3.js`

A lot of the chain works exactly the same as it did before so you will be able to read this here [OLD CHAIN](https://github.com/RooyyDoe/functional-programming/wiki/Functional-data-cleaning) I will explain my new functions and everything I have changed later in this page.



## ES6 Modules

I separated my code into four files 

## Refactoring dirty code
