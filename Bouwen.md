# 🐵 Vervoerregio Amsterdam API

Om Toolgankelijk server side te kunnen maken, heb ik toegang gekregen tot de [Vervoerregio Amsterdam API](https://api.vervoerregio-amsterdam.fdnd.nl/). Hiermee kan ik alle benodigde content ophalen om onder andere de principes en richtlijnen dynamisch te maken.

```js
const url = 'https://api.vervoerregio-amsterdam.fdnd.nl/api/v1/principes'
```

# 🧰 EJS en Express

Verder heb ik mijn statische website kunnen onderverdelen in partials. Deze hoef ik nu maar één keer aan te passen en vervolgens op iedere pagina kunnen aanroepen. Dit maakt ook het toepassen van Routing mogelijk. Hieronder staat een route voor het toolboard waar ik met de volgende code naartoe kan navigeren via een nav partial.

Route in app.js
```js
app.get('/toolboard', function (request, response) {
  fetchJson(url).then((data) => {
  response.render('toolboard', {data: data, active: '/toolboard'})
  })
})
```

list item binnen de nav met active state check
```ejs
<a <% if(active=="/" ) {%> class="active"<%}%> href="/">
```