Svelte is the first framework I'm working with. I have no prior experience with any other framework.

Svelte is a relatively new framework. It more like a tool to compile components on the serverside, so the user only has to load a single Javascript file to render the app. It's very lightweight as a result.

One of the easy things Svelte has to offer is its syntax. For example, you can use curly brackets to use a Javascript variable in html.

```
<script>
    let name = "World";
</script>

<h1> Hello {name}!</h1>
```
Output:
`Hello World!`

You can import and use components:

```
<script>
   import Menu from './components/menu.svelte';
</script>

<div>
   <Menu />
</div>
```

You can also easily loop through an array with each. In this case it loops through data, an array in which I put my fetched data:

```
{#each data as source, i}
	<a href="details/{source.cho.value.slice(-6)}">
            <li>
		<h2>{source.modelNaam.value}</h2>
		<img src={source.imageModel.value} alt={source.modelNaam.value}>
	    </li>
        </a>
{/each}
```

You can easily pass data through to another component as a prop:

```
import Component from './components/Component.svelte'; 
let list = [1, 2, 3];

<Component data={list} />
```

Svelte is relatively new, so the community is quite small. Svelte offers documentation for their features but in a very basic context. If your application is a bit more complex and you run into an issue, chances are there are only a handfull of people with the same issue if any at all.