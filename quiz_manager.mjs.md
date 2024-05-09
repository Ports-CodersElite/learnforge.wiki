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

            h1{
                display: block;
                margin: auto;
                max-width: vw;
            }

            #progressBarContainer{
                display: block;
                margin: auto;
                width: 20%;
            }

            .cardStyle {
                display: block;
                margin: auto;
                max-width: 40vw;
            }

            .feedback-box{
                background: #e0e0e0;
                border-radius: 1em;
                margin: 1em;
                padding: 2em;
                font-size: large;
              
                flex-grow: 1;
                height: 20vh;
              
                display: flex;
                flex-direction: column;
              
                text-decoration: none;
                transition: background 0.2s ease;
                  -webkit-transition: background 0.2s ease;
                  -moz-transition: background 0.2s ease;
                  -o-transition: background 0.2s ease;
                  -ms-transition: background 0.2s ease;
              }

              h4{
                margin-left: 1em;
                font-style: normal;
                font-size: large;
                color: rgba(0, 0, 0, 0.553);
              }

              h1{
                padding: 1em;
              }

              h2{
                text-align: start;
              }

              .score-text{
                padding: 2em;
                margin-left: 1em;
                font-style: normal;
                font-size: large;
                color: rgba(0, 0, 0, 0.553);
              }
            
              }
        </style>
        `
    }
```
* Adds all styling to this web component

***
## manager()
```js
manager() {
        if (this.quiz.length > this.questionIndex) {
            this.questionCreator();
            return;
        }
        this.quizFeedback();
    }
```

***
## questionCreator()
```js
questionCreator() {
        this.question = document.createElement('quiz-question');
        this.question.create(this.quiz[this.questionIndex].question, this.quiz[this.questionIndex].options, this.quiz[this.questionIndex].answer);
        this.question.addEventListener('response', this.questionChecker);
        this.shadow.append(this.question);
    }
```
* 

***
## questionChecker(e)
```js
questionChecker(e) {
        if (e.detail.name === 'correct') {
            this.score += 1;
            this.scoreHTML.textContent = "Score: " + this.score + " / " + this.quiz.length;
            this.question.remove();
            this.questionIndex++;
            this.manager();
            return;
        }

        if (this.quiz.length > this.questionIndex) {
            this.incorrectQuestions.push(this.quiz[this.questionIndex]); 
        }

        this.questionIndex++;
        this.question.remove();
        this.manager();
    }
```
*

***
##

```js
quizFeedback() {
        this.scoreHTML.remove();
        this.feedbackTitle = document.createElement('h1');
        this.feedbackTitle.textContent = 'Feedback';

        this.feedbackScore = document.createElement('h3');
        this.feedbackScore.textContent = `You scored: ${this.score} / ${this.quiz.length}`;

        this.feedbackPercent = document.createElement('h4');
        this.feedbackPercent.textContent = `For an overall ${this.score / this.quiz.length * 100}%.`;

        this.feedbackIncorrectQs = document.createElement('h2');
        this.feedbackIncorrectQs.classList.add('mt-5')
        this.feedbackIncorrectQs.textContent = 'Your Incorrect Questions:';

        this.shadow.append(this.feedbackTitle, this.feedbackScore, this.feedbackPercent, this.feedbackIncorrectQs);

        console.log( this.incorrectQuestions );
        for(let i = 0; i < this.incorrectQuestions.length; i++){
            const card = document.createElement('div');
            card.classList.add(['feedback-box'], ['mb-3']);

            const cardHeader = document.createElement('div');
            cardHeader.classList.add(['card-header']);
            cardHeader.textContent = 'Question';
            
            const cardBody = document.createElement('div');
            cardBody.classList.add(['card-body']);

            const cardTitle = document.createElement('h5');
            cardTitle.classList.add(['card-title']);
            cardTitle.textContent = this.incorrectQuestions[i].question;

            const cardText = document.createElement('p');
            cardText.classList.add(['card-text']);
            cardText.textContent = "Correct Answer: " + this.incorrectQuestions[i].answer;

            card.append(cardHeader);
            cardHeader.append(cardBody);
            cardBody.append(cardTitle, cardText);

            this.shadow.append(card);
        }
    }
}
```
*