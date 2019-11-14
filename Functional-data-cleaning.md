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

