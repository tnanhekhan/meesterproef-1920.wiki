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
De tweede week ben ik bezig geweest met de styling van het CMS, het aanpassen van woorden en het hebben van meerdere woordenlijsten.

Voor de styling van de CMS wordt er gebruik gemaakt van CSS. Een paar CMD studenten van het vak Interaction Design hebben 



## Week 3

Hier is een voorbeeld van de database: 

![database-snippet](https://i.imgur.com/E03U426.png)


## Week 4

## Week 5