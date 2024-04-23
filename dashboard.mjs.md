# dashboard.mjs
## Basic information
* Main page user sees after logging in

***
## eventListeners()
```js
function eventListeners() {
    signOutbtn = document.querySelector('.signOut');
    signOutbtn.addEventListener('click', signOut);
    displayUserData();
}
```
* Links the signOutBtn object to the signOut() function on click

***