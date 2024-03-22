
### Project opstarten
 
#### Server.js 


```JS
In directus heb je data en informatie staan. Dit moet je fetchen

// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'

```

```JS
// Importeer het npm pakket express uit de node_modules map
import express from 'express'

```
```JS
// Maak een nieuwe express app aan
const app = express()
```
```JS
// Stel ejs in als template engine
app.set('view engine', 'ejs')
```
```JS
// Stel de map met ejs templates in
app.set('views', './views')
```
```JS
// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))
```

** hier begin je met het schrijven van de routes, en link je dus de pagina's mee **

Met Get haal je informatie op 

```JS
// Maak een GET route voor de index

app.get('/', function (request, response) {

  // Hierbij word de URL opgehaald en kun je er 
  // een Json file van maken i.p.v. dat het een link is. 
  // Als laatst wordt het vernoemd naar apiData

  fetchJson("https://fdnd-agency.directus.app/items/hf_companies").then((apiData) => {
   
    // Render index.ejs uit de views map en geef de opgehaalde data mee als variabele, genaamd companies
    response.render('index', {companies: apiData.data })
  })
})

```
**Als laats maak je een poortnummer aan en maak je een local host**

```JS
// stel hier je poortnummer in
app.set('port', process.env.PORT || 8000)
```
```JS
// Start express op, haal daarbij het zojuist ingestelde poortnummer op
app.listen(app.get('port'), function () {
  // Toon een bericht in de console en geef het poortnummer door
  console.log(`Application started on http://localhost:${app.get('port')}`)
})
```

**Hier heb ik een loop gemaakt**

Dit is een for each loop. Je start hem door hem te openen: <% companies.forEach(companie => { %>, vervolgens <br>
moet je hem ook weer sluiten: <% }) %>  


```JS

 <div class="container">
        <% companies.forEach(companie => { %>
        <input type="radio" name="bedrijven" />
        <label for="bedrijven">
              <p>
            <%= companie.name %>
            <%= companie.id %>
              </p>
        </label>
        <% }) %>  
```
