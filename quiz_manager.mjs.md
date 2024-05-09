# Quiz Manager
## Basic Information
* Container for individual quiz questions as one entity

***
* [constructor()](#constructor)
* [connectedCallback()](#connectedCallback)
* [addStyle()](#addStyle)
* [setQuestion(_name)](#setquestion_name)
* [setOptions(_options)](#setoptions_options)
* [setAnswer(_ans)](#setanswer_ans)
* [createInPage()](#createinpage)
* [submit(e)](#submite)
* [create(_question, _options, _answer)](#create_question-_options-_answer)

***
## constructor()
```js
constructor() {
        super();
        this.shadow = this.attachShadow({ mode: 'open'});
        this.manager = this.manager.bind(this);
        this.questionCreator = this.questionCreator.bind(this);
        this.questionChecker = this.questionChecker.bind(this);
        this.quizFeedback = this.quizFeedback.bind(this);
        this.incorrectQuestions = [];
        this.quiz = [
        {
            question: "Which one is NOT a HTML tag?",
            options: ["Body","Head","Toes","Footer","Div"],
            answer: "Toes",
        },
        {
            question: "What is CSS used for?",
            options: ["fun","styling a html doc","backend"],
            answer: "styling a html doc",
        },
        {
            question: "What is react used for?",
            options: ["front-end","back-end","middle"],
            answer: "front-end",
        },
        {
            question: "What is the base of hexidecimal?",
            options: ["24","10","12","16","14"],
            answer: "16",
        },
        {
            question: "What is the base of binary?",
            options: ["2","10","12","16","14"],
            answer: "2",
        },
        ];
        this.score = 0;
        this.questionIndex = 0;
    }
```
* Initalises all needed variables for later use.
***
## connectedCallback()

```js
connectedCallback() {
        this.addStyle();
        this.quiz = JSON.parse(sessionStorage.getItem('selectedQuiz'));
        sessionStorage.removeItem('selectedQuiz');
        this.scoreHTML = document.createElement('h1');
        this.scoreHTML.textContent = "Score: " + this.score + " / " + this.quiz.length;
        this.scoreHTML.classList.add('score-text');
        this.shadow.append(this.scoreHTML);
        this.manager();
    }
```
* Sets CustomEvents which triggered to show if the question is correct/incorrect.
***
## addStyle()
```js
addStyle() {
        this.shadow.innerHTML += `
            <head>
                <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet"
                integrity="sha384-T3c6CoIi6uLrA9TneNEoa7RxnatzjcDSCmG1MXxSR1GAsXEV/Dwwykc2MPK8M2HN" crossorigin="anonymous">
            </head>
            
            <body>
                <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"
                integrity="sha384-C6RzsynM9kWDrMNeT87bh95OGNyZPhcTNXj1NW7RuBCsyN/o0jlpcV8Qyq46cDfL"
                crossorigin="anonymous"></script>
            </body>

            <style>
                .hide{
                    display: none;
                }
            </style>
        `
    }
```
* Adds all styling to this web component
***
## setQuestion(_name)

```js
setQuestion(_name) {
        if(this.questionHTML === undefined) {
            this.questionHTML = document.createElement('h1');
            this.questionHTML.textContent = _name;
            this.shadow.append(this.questionHTML);
            return;
        }
        this.questionHTML.textContent = _name;
    }
```
* Sets the Question
***
## setOptions(_options)

```js
setOptions(_options) {
        this.options = _options;
    }
```
* Sets options from which the users chooses.

***
## setAnswer(_ans)

```js
setAnswer(_ans) {
        this.qustionAnswer = _ans;

        // Hidden on creation
        this.correctDiv = document.createElement('div');
        this.correctDiv.classList.add(['alert'], ['alert-success'], ['hide']);
        this.correctDiv.textContent = "Correct";

        // Hidden on creation
        this.incorrectDiv = document.createElement('div');
        this.incorrectDiv.classList.add(['alert'], ['alert-danger'], ['hide']);
        this.incorrectDiv.textContent = "Incorrect. Answer: " + this.qustionAnswer;

        this.shadow.append(this.correctDiv, this.incorrectDiv);
    }
```
* Sets Answers
***
## createInPage()

```js
createInPage() {
        this.questionHTML = document.createElement('h1');
        this.questionHTML.textContent = this.question;
        this.questionHTML.classList.add('fs-1');

        this.shadow.append(this.questionHTML);

        for(let i = 0; i < this.options.length; i++){
            const btn = document.createElement('button');
            btn.textContent = this.options[i];
            btn.classList.add(['btn'], ['btn-primary'], ['m-2']);
            btn.addEventListener('click', this.submit);
            this.shadow.append(btn);
        }
    }
```
* Creates the element on the ShadowDOM.
***
## submit(e)

```js
submit(e) {
        console.log("User Ans: " + e.target.textContent);
        console.log("Ans: " + this.qustionAnswer);
        
        if(e.target.textContent === this.qustionAnswer) {
            this.dispatchEvent(this.correctEvent);
            // Makes sure incorrect and correct arent displaying at same time
            if(!this.incorrectDiv.classList.contains('hide')){
                this.incorrectDiv.classList.add('hide');
            }
            this.correctDiv.classList.remove('hide');
            return;
        }
        this.dispatchEvent(this.incorrectEvent);
        // Makes sure incorrect and correct arent displaying at same time
        if(!this.correctDiv.classList.contains('hide')){
            this.correctDiv.classList.add('hide');
        }
        this.incorrectDiv.classList.remove('hide');
    }
```
* This checks if the answer is correct/incorrect.
***
## create(_question, _options, _answer)

```js
create(_question, _options,  _answer) {
        this.setAnswer(_answer);
        this.setOptions(_options);
        this.setQuestion(_question);
        this.createInPage();
    }
```
* This creates the question and sets all its attributes.