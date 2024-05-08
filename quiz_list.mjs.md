# quiz_list.mjs
## Basic information
* This file adds functionality to the html page that shows the user a list of their quizzes

***
## init()
```js
function init() {
    let quizzes = [];
    db.getQuizzes(sessionStorage.getItem('uid'), (res) => {

        for(let i = 0; i < res.length; i ++) {
            quizzes.push({
                quizName: JSON.parse(res[i]).quiz_title,
                questions: JSON.parse(res[i]).questions
            });
        }
        let quizListManager = document.querySelector('#quizListManager');
        quizListManager.setQuizes(quizzes);
    });
}
```
* Called on page load