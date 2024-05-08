# join_class.mjs
## Basic information
* put here

***
## function joinClass()
```js
function joinClass() {
    console.log(sessionStorage.getItem("uid"), ", INVALUE: ",joinCodeInput.value);
    db.joinClass(sessionStorage.getItem("uid"), joinCodeInput.value);
}
```

