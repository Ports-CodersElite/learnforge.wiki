# auth.mjs
## Basic information
* For authenticating and logins and registrations through Firebase


***
## createUser(email, password, role, redirUrl)
```js
    export function createUser(email, password, role, redirUrl) {
      createUserWithEmailAndPassword(auth, email, password, redirUrl)
        .then((userCredential) => {
          setDbRole(role, userCredential);
          alert(`${userCredential.user.email} Has been created.`);
          window.location.href = redirUrl;
        })
        .catch((error) => {
          alert(`ERROR CODE: ${error.code} ERROR MESSAGE: ${error.message}`);
        });
}
```
* Takes in email, password and role as a string then creates the user with that information.
* Takes in url to login page/anywhere else.
