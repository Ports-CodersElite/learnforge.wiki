# create_quiz.mjs
## Basic information
* 

***
## init()
```js
function init() {
    quiz_creator = document.querySelector('#quizCreator');
    quiz_creator.addEventListener('quiz-created', uploadQuizToDb);
}
```
* Init for when page loads

***
## uploadQuizToDb(e)
```js
function uploadQuizToDb(e) {
    const uid = sessionStorage.getItem('uid')

    if (uid === null) {
        console.log('error user not loggd in');
        return;
    }
    db.uploadQuiz(uid, quiz_creator.output.quizName, JSON.stringify(quiz_creator.output.questions));
}
```
* Uploads quiz from page into database

