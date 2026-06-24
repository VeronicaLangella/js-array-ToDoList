# Esercizio
Stai sviluppando una "To-Do List": dato un array di task già presenti, chiedi all'utente di aggiungere una nuova attività.

## Codifica
```js
const list = ["pagare la bolletta", "comprare il pane", "mandare e-mail", "chiamare fornitore"];
const newActivity = prompt("aggiungi nuova attività");
list.push(newActivity);
console.log(list);
```