# Vindt hier alle gewerkte dagen 

***

## Dag 1: 12-2-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Wij hebben met het team een team canvas gemaakt, hier staan onze teamwaardes en doelen in.
Deze kan je vinden op [de pagina van de teamcanvas](https://github.com/TomDeeterink1/connect-your-tribe-squad-page/wiki/Team-canvas).
* Ik heb 6 snelle schetsen gemaakt voor de layout, en heb deze ook doorgenomen met mijn teamgenoten.
* Ik heb een brainstorm gedaan over de pagina, en deze ook uitgeschreven, deze kan je vinden bij [de pagina ontwerpen](https://github.com/TomDeeterink1/connect-your-tribe-squad-page/wiki/2.-Ontwerpen)

Ook ben ik vandaag begonnen aan het ontwerpen van mijn pagina in Figma.
Deze komt uiteindelijk in [de pagina ontwerpen](https://github.com/TomDeeterink1/connect-your-tribe-squad-page/wiki/2.-Ontwerpen) te staan.

## Dag 2: 13-2-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Begonnen aan de index.ejs, hier heb ikalvast wat dingen klaargezet.
* Ik heb de stylesheet voor de website alvast klaargezet, dit gaat over de `:root`.
* Ik heb verder geschreven aan mijn wiki

Ook heb ik met behulp van het "internet" een functie geschreven in js:
```js
// Bepaal alle hexadecimale kleurcodes die een kleur kan hebben
const colors = ["9DE5A4", "FFBABA", "3D5E85", "EE9DF0", "656262", "ECEE89", "A2FAE5", "272222", "FB8888", "B7FF95", "E385CF", "B4CCF0"];

// Haal een willekeurige kleur op uit de array
function generateNewColor() {
    const randomIndex = Math.floor(Math.random() * colors.length);
    return '#' + colors[randomIndex];
}

function cardcolor() {
    // Haal de elementen met de class "card" op
    const cardElements = document.querySelectorAll(".card");
    // Voor elke kaart, genereer een andere achtergrondkleur
    cardElements.forEach(function(card) {
        card.style.background = generateNewColor();
    });
}

// haal de cardcolor op
cardcolor();


```