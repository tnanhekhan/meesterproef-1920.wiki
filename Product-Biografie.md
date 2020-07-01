Dit is mijn product biografie voor [Vocab](https://github.com/tnanhekhan/vocab) in samenwerking met [Heralt Levant](https://github.com/heralt). Ons product bestaat uit twee onderdelen, een Voice Interface en een CMS. [Heralt](https://github.com/heralt) heeft voornamelijk aan de CMS gewerkt en [ik](https://github.com/tnanhekhan) heb voornamelijk aan de CMS gewerkt. 

Voor dit project hadden we vijf sprints gehad waarbij elke sprint 1 week duurt. 

## Inhoudsopgave
- [Week 1](#week-1)
- [Week 2](#week-2)
- [Week 3](#week-3)
- [Week 4](#week-4)
- [Week 5](#week-5)

## Week 1
Dit is de allereerste week van het project. Deze week heb ik het CMS opgezet. Voor dit project gebruiken wij [Firebase](https://firebase.google.com/). Firebase is een ontwikkelplatform van Google dat voor ons de infrastructuur opzet. Denk bij infrastructuur bijvoorbeeld aan het beheren van accounts, het uploaden van afbeeldingen, het beheren van een database en dergelijke. Ook werkt Firebase goed samen met [Dialogflow](https://cloud.google.com/dialogflow/docs) waarmee we onze Voice Interface gaan bouwen.

Deze week hebben we een kleine applicatie geleverd waar je een woord naar een database kan sturen en daarna te zien krijgt op de Voice Interface. Ook kan je het woord verwijderen van de database.

De applicatie is gebouwd met [Express](https://expressjs.com/) en [Cloud Functions](https://firebase.google.com/docs/functions) van Firebase. Express serveert de benodigde pagina's van de CMS. Deze express app draait dan op de Cloud Functions van Firebase in plaats van een Node server zoals Heroku. Door middel van [Firebase Hosting](https://firebase.google.com/docs/hosting) kan de applicatie gedeployd worden naar een site. Voor Vocab is de site: https://vocab-project.web.app/.

Voor Vocab moeten woordenlijsten beheerd kunnen worden. Dat betekent dus woorden toevoegen, ophalen, aanpassen en verwijderen: [CRUD](https://nl.wikipedia.org/wiki/CRUD)-operaties. Voor CRUD is er een database nodig. De database die gebruikt wordt, is de [Cloud Firestore](https://firebase.google.com/docs/firestore) van Firebase. De database is een Document-oriented database net als bijvoorbeeld [MongoDB](https://www.mongodb.com/). Woorden kunnen toegevoegd worden aan de database met een HTML POST form:

```html     
<form method="post">
  <label for="fname">Word for database</label><br>
  <input type="text" id="word" name="word" placeholder="Enter a word here:" required><br>
  <input type="submit" value="Submit Word">
</form> 
```

HTML forms gaan voor het hele CMS gebruikt worden zodat het CMS ook gewoon werkt zonder Javascript. Verwijderen van woorden gaat ook door middel van een HTML form.

## Week 2
De tweede week ben ik bezig geweest met de styling van het CMS, het aanpassen van woorden en het toevoegen, ophalen, aanpassen en verwijderen van meerdere woordenlijsten.

Voor de styling van de CMS wordt er gebruik gemaakt van CSS. Een paar tweedejaars CMD studenten vormen het design team voor dit project. Het design team heeft een Adobe XD prototype gemaakt en op basis daarvan maken wij het ontwerp voor het CMS. Hier is een gedeelte van het prototype:

![Adobe XD](https://i.imgur.com/DC26sg7.png)

Naast de styling van het CMS, kunnen ook bestaande woorden gewijzigd worden en nieuwe woordenlijsten beheerd worden. Deze operaties gebeuren ook met een HTML POST form zoals in week 1 is omschreven. Hier is een codesnippet hoe een woord bijvoorbeeld gewijzigd wordt in de back-end:
```javascript

        db.collection("wordlists").doc(req.params.listId).listCollections()
            .then(collections => {
                const collectionId = collections[0].id;
                db.collection("wordlists").doc(req.params.listId).collection(collectionId).doc(req.params.wordId)
                    .update({word: req.body.word, timestamp: Date.now()})
                    .then(() => {
                        res.redirect(`/cms/word-lists/${req.params.listId}`);
                    });
            });
```
Alle woordenlijsten bevinden zich in de collection genaamd "wordlists". Deze "woordenlijstenlijst" heeft meerdere woordenlijsten met een unieke gegenereerde ID. Door deze unieke ID kan er dus nooit een verkeerde woordenlijst aangepast of verwijderd worden omdat deze toevallig dezelfde ID heeft als een andere woordenlijst.

Deze woordenlijsten hebben ieder twee velden en een collection. De twee velden zijn de naam/categorie van de woordenlijst en een unix timestamp om bij te houden wanneer een lijst is aangemaakt. De collection van de woordenlijst is waar de woorden van een woordenlijst zich bevinden. Deze woorden hebben zelf een unieke id en twee velden. De velden zijn een string van het woord en een unix timestamp van wanneer het woord is aangemaakt.

Firebase Cloud Functions heeft een vrij simpele api/sdk voor Node.js. Om een woord aan te passen hoef je alleen `.update()` aan te roepen met de een object van de velden die je wilt aanpassen, zoals ook hierboven in de snippet staat.

Hier is een screenshot van de database structuur: 

![database-snippet](https://i.imgur.com/E03U426.png)

## Week 3
Tijdens de derde week van het project heb ik het uploaden van afbeeldingen en het uploaden van excel-bestanden geïmplementeerd. Ook ben ik begonnen aan het refactoren van hoe de applicatie in elkaar zit. Naast programmeren hebben we deze week ook een meeting met het design team gehad om onze vooruitgang te showcasen.

Om afbeeldingen op te slaan maak ik gebruik van [Cloud Storage](https://firebase.google.com/docs/storage) van Firebase. Ik heb hiervoor gekozen zodat we geen afbeeldingen hoeven te blobben en in de database op te slaan. Dit zorgt ervoor dat de reads naar de database ook vrij snel blijven. Afbeeldingen worden niet geupload naar de public/static folder waar alle statische assets van de website zich bevinden.

Cloud Storage slaat de afbeelding op in een bucket waarbij er een link gegenereerd wordt naar een de CDN waar de afbeelding is opgeslagen. Deze link kan je dan in de `src` van een `<img>` doen.

Er waren een aantal problemen met het uploaden van afbeeldingen. Wanneer de afbeelding getransformeerd werd naar een Buffer en geüpload werd naar Cloud Storage, kon de afbeelding niet getoond worden. Dat lag uiteindelijk aan hoe Firebase Cloud Functions een POST van forms met `enctype="multipart/form-data"` afhandeld.  Dit probleem is opgelost met het toevoegen van [deze middleware](https://www.npmjs.com/package/express-multipart-file-parser) aan de express app.

Voor het uploaden van een Excel-bestand heb ik gebruik gemaakt van [deze library](https://www.npmjs.com/package/xlsx). De applicatie ondersteunt alleen xls en xlsx bestanden. Alle woorden die veranderd moeten worden in een woordenlijst moeten zich in de A-kolom van het excel-bestand bevinden. Hier is een snippet hoe ik de library heb gebruikt:
```javascript
const {
        mimetype,
        buffer,
    } = req.files[0]
    const workBook = xlsx.read(buffer, {type: "buffer"});
    const worksheetArray = xlsx.utils.sheet_to_json(workBook.Sheets[Object.keys(workBook.Sheets)]);
    const uploadedWordList = worksheetArray.map(field => {
        return {word: field[Object.keys(field)], timestamp: Date.now()};
    });
    uploadedWordList.unshift({word: Object.keys(worksheetArray[0])[0], timestamp: uploadedWordList[0].timestamp});
```

Deze week ben ik ook begonnen aan een refactor. Het probleem was dat de code echt door elkaar was en er niet echt heel [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) werd geprogrammeerd. Er werd  bijvoorbeeld elke keer een nieuwe database instantie aangemaakt per view. Dit gebeurde allemaal ook in dezelfde router klasse. Het idee was dus om de applicatie in gedeeltes op te splitsen, een beetje volgens de [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)-architectuur. Elke view zoals bijvoorbeeld `/word-lists` heeft nu zijn eigen controller in plaats van dat bijv. database calls in de router gebruikt.

## Week 4
Deze week heb ik verder gewerkt aan het refactoren van de applicatie en heb ik ook een authenticatie systeem geimplementeerd.

Qua refactoren had het probleem te maken met het aanmaken van nieuwe database instanties per controller. Dit heb ik opgelost door een soort repository design pattern te implementeren. Alle database calls worden uit de controller gehaald en in de repository gedaan. Elke controller heeft zijn eigen repository die dan promises return met de data. Het enige wat de controller nu hoeft te doen is deze data door te geven aan de view. Hier is een snippet van een functie uit een repository:

```javascript
const firebaseService = require("./db/firebase-service");
const db = firebaseService.db;
const WORDS_COLLECTION_NAME = firebaseService.WORDS_COLLECTION_NAME;
const wordListsCollection = firebaseService.wordListsCollection;

module.exports.getWordLists = () => {
    return new Promise((resolve, reject) => {
        return wordListsCollection.get()
            .then(snapshot => {
                snapshot.docs.forEach(doc => {
                    if (doc.data().name.length === 0) {
                        // Clears empty collection so word lists don't fill up with empty word lists
                        wordListsCollection.doc(doc.id).delete();
                    }
                });
                return resolve(snapshot.docs);
            })
            .catch(reason => {
                return reject(reason);
            });
    });
```

Een repository is de enige die toegang heeft tot Firebase services zoals Cloud Storage of de database zodat onbevoegde klassen geen toegang hebben tot de database en zomaar dingen kunnen wijzigen.

Authenticatie heb ik geïmplementeerd met behulp van [Firebase Authentication](https://firebase.google.com/docs/auth). Dit is gedaan zodat alleen bevoegden, data kunnen aanpassen. Het probleem met de Firebase authenticatie is dat het inloggen alleen werkt met Javascript. Het houdt zich dus niet ecjt aan Progressive Enhancement, want login is toch deel van core functionaliteit. Dit is jammer omdat de rest van de applicatie wel gewoon werkt zonder Javascript. Hier is een stukje van het javascript in de client:
```javascript
            firebase.auth()
                .signInWithEmailAndPassword(usernameInput.value, passwordInput.value)
                .then(success => {
                    firebase.auth().currentUser.getIdToken(true)
                        .then(idToken => {
                            post(window.location.href, {idToken: idToken});
                        });
                })
```
Deze `signInWithEmailAndPassword` is niet beschikbaar in de Node.js Firebase SDK. Er word wel een `idToken` naar de server gestuurd voor een mogelijke session implementatie.

## Week 5
Dit is de laatste week van het project. Donderdag is de laatste demo voor de opdrachtgever en vrijdag is de Expo waar we ons product voor iedereen presenteren. Deze week gin voornamelijk over de puntjes op de i zetten. Ik heb in de CMS een account administratie gedeelte gemaakt zodat de opdrachtgever kan beheren wie toegang heeft tot de app. Verder was het deze week vooral bugfixes en toevoegen van kleine interacties.

Qua kleine veranderingen heb ik onder andere: een favicon toegevoegd, [confirm](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm)-dialogs toegevoegd en een paar css wijzigingen zoals ronde hoeken bij buttons.
