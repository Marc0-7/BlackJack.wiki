## Funzioni utili

### Funzione random
let rand = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;

### Funzione stoppa tempo
- da usare dentro una funzione "async" con prima "await"

function sleep(ms)

{

return new Promise(resolve => setTimeout(resolve, ms));

}

### Funzione rimuovi elementi 

- tramite ID

document.getElementById("elemento").remove();

### Creazione e aggiunta di nuovi elementi 
- tramite ID

let nuovoElemento = document.createElement("h2");

h2.textContent = "namocuu";

document.getElementById("elemento").appendChild(h2);
