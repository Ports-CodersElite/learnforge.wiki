# db_init.js
## Basic information
* This file needs to be run only once to create the database file
* It doesn't need to be used after this

```js
function init() {
    console.log("INITIALIZING DB");
    const db = new sqlite3.Database("./server/learnforge.db", sqlite3.OPEN_READWRITE, (err) =>{
        if (err) return console.error(err.message);
    });
    db.exec(sql, (err) => {
        if (err) return console.log(err.message);
    });
}

```