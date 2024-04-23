# Quiz Manager
## Basic Information
* Container for individual quiz questions as one entity

***
## constructor()
```js
constructor() {
  super();
  this.shadow = this.attachShadow({ mode: 'open'});
  this.addStyle();
  this.question;
  this.options = [];
  this.qustionAnswer;
  this.setOptions = this.setOptions.bind(this);
  this.createInPage = this.createInPage.bind(this);
  this.setQuestion = this.setQuestion.bind(this);
  this.submit = this.submit.bind(this);
  this.setAnswer = this.setAnswer.bind(this);
  this.create = this.create.bind(this);
  this.addStyle = this.addStyle.bind(this);
  }
```

***
## connectedCallback()

```js
connectedCallback() {
    this.correctEvent = new CustomEvent("response", {
        detail: {
            name: "correct",
        },
    });
    this.incorrectEvent = new CustomEvent("response", {
        detail: {
            name: "incorrect",
        },
    });
}
```