# Week 1

## 15-10-19

### Starting off with Svelte

I chose to work with the framework Svelte. 
To get to know the framework I did the Svelte tutorial. It is a step-by-step [tutorial](https://svelte.dev/tutorial/basics) going through most features Svelte has to offer. I learned about the way you can use components and how to use them in the .svelte files.

I cloned the Svelte template to a seperate repository to potentially further a Svelte boilerplate. This gives a good basis to start working on the app. I plan on adding all sorts of scripts to the boilerplate in the future.
Before I started working on my own project, I played around with some svelte code in a codesandbox. The tutorial introduced me to a couple different aforementioned features but I did not fully understand them yet. To start understanding them, I had to play around with some actual code.

I created this Github repository for the project itself. Needless to say you can find all my code in this repository.

I had to get used to the Github CLI again after not having used it for a while. Github still confuses me every now and then and I make some time costly mistakes.
I am still getting used to coding in its entirety after not having coded for a while.

## 16-10-19 

### Concepting and starting off with SPARQL

This day I spent a lot of time on concepting the project. I started the day by chosing a certain subject to build the project around. I had some difficulties coming up with a good concept that I was happy with. At first I wanted to do something with different kinds of weapons in asia. My second thought was to base the project around Japan, but I couldn't find any specific topics that had enough data or that interested me enough. In the end I came up with a concept that revolves around showing architectural models on a chart of Indonesia.

### Concept in short:

> Indonesian architecture throughout the years.
> A visualisation of Indonesia on which every prominent location is indicated with a certain architecture.
> You can navigate through the years and watch the architecture of every location change.
> You can get more information about a certain architecture by clicking on it.

You can find more about the concept in the concept page on this wiki.

After I formulated the concept in a statisfying way, I pitched the concept to Cindy Zalm, the head of collectionmanagement of the museums. She liked the idea of having an interactive map, so I continued with this concept.
I started trying to gather the data I need with SPARQL. I have used SPARQL on one occasion before this class. That was around 1.5 years ago, so I did need a refresher. Luckily, Ivo Zandhuis gave us a lecture about SPARQL. I kind of have an idea of the data I want, but I have no idea what query to write to get it. I asked Ivo Zandhuis for help and he helped me formulate my query to get the data I needed.

## 17-10-19

### Implementing SPARQL query and rendering data

I implemented my SPARQL query in my code and I'm logging data in the browser. With the code Laurens provided.
I played around with my data and Svelte to render all pictures and titles in the browser. I used the svelte each function to loop through all the house models in my fetched data and I display the title and image of each house model. I wrapped each house model section in a link in preparation for the detail pages.

## 18-10-19

### Svelte routing and starting off with detail pages

I added routes to my app with [Svelte routing](https://github.com/EmilTholin/svelte-routing). This allows me to start working on the detail page component for the house models.
I tried adding detail pages for each model but I don't know how to grab the data I need for the specific house I click on. I tried putting the model URI in the detailpage link to create unique links for each model, but an entire URI link inside a URL link is pretty dirty.

# Week 2

## 28-10-19

### Detail page queries and fetching new data

I continued work on finding a way to make the detail pages work for each house model. I made it so each model links to the detail page and adds their unique part of the URI to the URL. This allows me to then retrieve the unique part of the URI on the detail page, to then put in a SPARQL query to fetch data about that one house model. When you navigate to the detail page of a house model, the query I need to fetch the data is logged in the console. The next step is to actually fetch the data when you navigate to a page.


## 29-10-19

### Github struggles, detailpage Trial & error and switch to VSC

I started the day off with some major github struggles. I accidently pulled and old version from two weeks ago and overwrote my work. Luckily, I managed to revert to a commit from yesterday that I forgot to push to the remote branch, but was still on my local branch. A lot of today was spent on this writing this wiki and my readme. I did not manage to display newly fetched data on the detail page. I can log it in the console, but I need to retroactively edit the html when the fetch is done. I'm not sure how to do this yet, I'm tried making the fetch function work asynchronous, but that does not fix the issue of retroactively editting the content.

I switched to Visual Studio Code today on recommendation of [Martijn Keesmaat](https://github.com/MartijnKeesmaat/frontend-applications). This is helping my with my Github struggles, as VSC is very easy to use when it comes to Github.

## 30-10-19

### Working detail page and starting to style the app

I started today continueing where I left off trying to get my newly fetched detail page data to render. I tried using the Svelte [Await blocks](https://svelte.dev/tutorial/await-blocks), in hopes that it would await the detail page fetch before rendering html. This did not work at all, the same problem persisted. After hopelessly trying some more things, Martijn told me to use the Svelte [If blocks](https://svelte.dev/tutorial/if-blocks). This allowed me to add a condition to the if statement: If the length of the array in which I push my newly fetched detail page data is equal to one, render the html.

This allows Svelte to render the data after the fetch is done.

```
{#if detailData.length == 1}
	<h1>{detailData[0].modelName.value}</h1>
	<img src={detailData[0].imageModel.value} alt="">
{/if}
```

I'm coming close to the deadline and I had not done anything about styling. I decided to spend the end of the day on making my application somewhat presentable.

![](https://github.com/RobinFrugte97/frontend-applications/blob/master/src/Screenshot_14.png)

## 31-10-19

I started today putting a lot of code in seperate components. I also tried deploying my app on Netlify, but I ran into some issues. Svelte Routing throws an error when I try to deploy it. I mainly spent this day on creating my detail page and splitting it up in different components.