# Dashboard.mjs
## Basic information
* Main page user sees after logging in

```js
function eventListeners() {
    signOutbtn = document.querySelector('.signOut');
    signOutbtn.addEventListener('click', signOut);
    displayUserData();
}
```
* Causes the signOutBtn object to call signOut() when clicked

