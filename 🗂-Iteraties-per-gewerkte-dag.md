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

## Dag 3: 15-2-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Ik ben bezig geweest om mijn website toegankelijk te maken, je kan nu elke kaart bereiken met de tab toets, en enter.
```css
:hover, :focus-visible ,:focus-within{
      background-color: var(--primary);
      width: 100%;
      height: 200px;
      display: flex;
      flex-direction: row;
      justify-content: center;
      align-items: center;
      border-radius: var(--radius-medium);
      transition: ease-in 0.2s;
    }

```
* Ik ben bezig geweest met onderzoek naar het filteren van json date in een aparte js file.
* Hier heb ik een template functie voor gemaakt, de if else functie werkt en loopt goed. Alleen moet de juiste content nog gekozen worden.

```js

function filter() {
    const selector = document.querySelector('.filter');

    selector.addEventListener('change', function() {
        let selectedValue = this.value;
        if (selectedValue === 'none') {

            console.log('no filter')

        } else{

            if (selectedValue === 'name') {
                console.log('this is a name')
            } 
            
                else {
                    if (selectedValue === 'surname') {
                        console.log('this is a surename')
                    } else{
                        
                        console.log('no filter')
                    }
                    
            }
        }
        
    });
}

filter();


```
## Dag 4: 18-2-2024
**Belangrijke punten die ik vandaag gedaan heb**
* Ik heb de volledige pagina omgebouwd naar het nieuwe systeem.
* Hiervoor heb ik de kaarten her-ontworpen en css media queries toegepast voor de responsive code.
* Ook heb ik een filter gemaakt die mees crollt met de pagina, en op responsive een andere positie op zich neemt.

```css
section{
  scroll-behavior: smooth;
  max-width: 1200px;
  margin: 0 auto;
  padding: var(--large) var(--medium);
  & .filters{
    background-color: var(--main);
    width: min-content;
    box-shadow: 0.8px 1.7px 3.7px hsl(0deg 0% 0% / 0.24);
    padding: var(--medium);
    position: fixed;
    height: 200px;
    border-radius: var(--small);
    & select{
      padding: var(--small) var(--medium);
      text-indent: 0px;
      background-color: var(--main);
      border-radius: var(--button);
      border: 2px solid var(--primary-low);
      color: var(--primary-low);
      width: 200px;
      font-size: 18px;
      font-weight: 600;
      transition: ease-in 0.1s;
      &:hover{
        cursor: pointer;
        background-color: var(--primary-low);
        color: var(--main);
        border-radius: var(--button);
        transition: ease-in 0.2s;
      }

  }
  
  }
}

```
_de nieuwe filter in css_

## Dag 5: 25-2-2024
Na een week vakantie ben ik weer verder gegaan met de pagina, vandaag heb ik vooral de focus gelegd op het designen van een interactie op `:hover`, dit heb ik gedaan met:
```css
transform: rotate3d(1, 5, 1, 15deg) scale(102%);
```

Ook heb ik iets gedaan waarvan ik niet wist dat het kon: een dubbele box-shadow, voor een leuk effect op de kaart en image. Dit ziet er dan als volgt uit in de code:
```css
box-shadow: inset  0.8px 1.7px 3.7px hsla(0, 0%, 0%, 0.44), 0.8px 1.7px 3.7px hsl(0deg 0% 0% / 0.24);
```

_In de pagina zie je dan op `:hover` dat er een "outer" box shadow is, en ook een "inner" box shadow_

<img width="244" alt="Schermafbeelding 2024-02-25 om 14 54 38" src="https://github.com/TomDeeterink1/connect-your-tribe-squad-page/assets/144009665/82fdc2a0-ef21-4684-930d-2ddd4f6729da">

## Dag 6: 28-2-2024

Ik heb vandaag de server werkend gemaakt (voor het versturen van berichten) hier had ik de volgende code voor nodig:
```js
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

```

Ook heb ik verder gewerkt aan de pagina, en deze wat meer gefinetuned.

## Dag 7: 29-2-2024

1. Ik heb vandaag verder gewerkt aan de detail pagina.
2. Ook heb ik vandaag verder gewerkt aan de wiki.
3. Ik heb vandaag verder aandacht besteed aan responsive.
4. Ook heb ik een aantal WCAG testen gedaan.

_Screenshot huidige detail pagina:_


***


<img width="744" alt="Schermafbeelding 2024-02-29 om 16 49 00" src="https://github.com/TomDeeterink1/connect-your-tribe-squad-page/assets/144009665/958d6f71-f8ef-4c15-8291-240915a75885">
