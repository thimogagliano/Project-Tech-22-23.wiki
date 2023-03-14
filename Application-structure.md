# Application structure

### Cliënt / server work flow
Hoe de cliënt samenwerkt met de server is in een stukje voorbeeldcode hieronder te zien. Wanneer er op de pagina '/social' wordt gezocht naar een muziekgenre, wordt de input met een POST request gestuurd naar '/socialresult' via onderstaande route. Hierbij wordt de input omgezet in een variabele wat kan worden gebruikt in een `query` waarmee MongoDb kan zoeken naar data in de verbonden database wat wordt opgeslagen in `cursor`. Vervolgens wordt deze data van de `cursor` omgezet in leesbare data voor de HTML wat wordt opgeslagen in de variabele `data` die in 
```javascript
res.render('./pages/socialresults', {
        title: 'Social results',
        data,
        formData
    });
```
wordt meegegeven bij het laden van de pagina. Hieronder is de pagina van '/socialresults' te zien waarin deze `data` wordt omgezet in de HTML door middel van een `forEach` functie wat in de tweede afbeelding is te zien.
![workflow-server-client](https://user-images.githubusercontent.com/94388546/224976496-6d93fe76-3922-4c7b-b523-b45322ba8994.jpg)
![client-server-voorbeeld](https://user-images.githubusercontent.com/94388546/224979061-e63adeeb-8d7b-4c5f-89a9-61811da82344.jpg)

Dit wordt gedaan in de `server.js` waarbij er een verbinding plaatsvindt met de MongoDb database door middel van onderstaande code.
```javascript
const uri = process.env.MONGODB_URI;
const client = new MongoClient(uri, {
    useNewUrlParser: true,
    useUnifiedTopology: true,
    serverApi: ServerApiVersion.v1
});
const myDB = client.db(process.env.DB_NAME);
const myColl = myDB.collection(process.env.DB_COLL);
```

vervolgens kan de client worden verbonden met:
```javascript
client.connect((err) => {
    console.log('Database verbonden');
});
```

Vervolgens kunnen er POST en GET request worden gedaan met 'Express' waarin kan worden gecodeerd wat er moet gebeuren bij het aanroepen van de desbetreffende route. Daarna wordt er met de view engine van `Ejs` een pagina geladen waarin data kan worden geïnjecteerd.
```javascript
app.post('/results', async (req, res) => {
    const likedUser = req.body.like;
    console.log(likedUser);
    // https://www.mongodb.com/docs/drivers/node/current/fundamentals/crud/write-operations/change-a-document/
    const filter = { gebruikersnaam: likedUser };

    const updateDocument = { $set: { liked: true } };

    const update = await myColl.updateOne(filter, updateDocument);

    // const update = await myColl.updateOne({_id: new ObjectId(id), $set: {liked: true}});

    res.render('./pages/results', { title: 'Results', likedUser });
});
```