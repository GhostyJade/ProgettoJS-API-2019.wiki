# app.js

This script manage all the game logic.
It's the responsable to fetch images from [Unsplash](https://unsplash.com) and questions from [Open Trivia DB](https://opentdb.com/).

**Global variable**
- data: array that stores all questions' data
- theCorrectAnswer: variable that stores the correct answer
- unsplashApiKey: Unsplash API key (**i know that it isn't a good practice to store API key as public, but I hadn't found any API that is at the same level as Unsplash**)

- image: 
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