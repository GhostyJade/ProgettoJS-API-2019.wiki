Questo script gestisce tutta la parte logica del gioco. Si occupa di eseguire fetch di immagini da [Unsplash](https://unsplash.com) e di domande da [Open Trivia DB](https://opentdb.com/)

**Variabili globali**
- data: array che contiene i dati delle domande
- theCorrectAnswer: variabile che tiene salvata la risposta corretta, data una domanda
- unsplashApiKey: chiave per l'API di Unsplash (**so benissimo che non è una buona pratica salvare le chiavi in pubblico, ma non ho trovato nessuna API che facesse lo stesso servizio al livello di Unsplash**)

- image: immagine che viene visualizzata durante la partita
- text: 
- btnNextQuestion: 
- btnCheckQuestion: 
- options:
- result:
- masterContainer:
- subContainer:
- onscreenScore:

- score:
- currentQuestion:
- totalQuestions: 
- submitted:

**Metodi / funzioni**
- shuffle:
- getQuestions:
- createRadioElement:
- recreateButtons:
- dispatchQuestion: 
- getImage: 
- createAlert:
- checkAnswer:
- initButtons:
- updateOnScreenScore:
- elementFactory:
- showScores: