Svelte is a relatively new framework. It more like a tool to compile components on the serverside, so the user only has to load a single Javascript file to render the app.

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
