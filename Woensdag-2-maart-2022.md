## Wat ben ik aan het doen?
Vandaag ben ik bezig met de interactie van mijn website. Ik had als idee om de verschillende categorieën in een cirkel weer te geven en wanneer er op geklikt/ gehoverd wordt, de menu items van die categorie tevoorschijn komen. 

Ik heb wel een CSS warp path generator gevonden, ik weet alleen niet of ik dit mag gebruiken. (https://csswarp.eleqtriq.com/ ) Voor nu heb ik de verschillende items in flexbox weergegeven. 

## Wat is gelukt?
Het is mij gelukt met behulp van [CSS Tricks](https://css-tricks.com/solved-with-css-dropdown-menus/) de menu items te verbergen en met een hover tevoorschijn laten komen.
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/Screenshot%202022-03-02%20at%2012.06.17.png?raw=true)
```css
/* verbergen van de menu items en/of quotes  */
main section dl, blockquote {
    opacity: 0;
    display: none;

}
/* hiermee spreek je direct children van de section aan */
main section:hover > dl{
    opacity: 1;
    display: block;

}

/* Er wordt nog een leuk vormpje aan toegevoegd */
main section > dl::before{
    clip-path: polygon(100% 80%, 0 80%, 50% 0);
    transform: rotate(180deg);
    content: "";
    background-color: rgb(34, 182, 46);
    width: 300px;
    height: 300px;
    position: fixed;
    margin-top: -100px;
    mix-blend-mode: difference;
    z-index: -99;
}
```

## Wat kan anders?
Ik vind het leuk dat de menu items tevoorschijn komen wanneer er gehoverd wordt maar misschien is het een beter idee om dit met click event te doen. Ik heb een beetje op Google gezocht hoe ik dit alleen met CSS zou kunnen doen en dit is mogelijk met de ['checkbox hack'](https://css-tricks.com/the-checkbox-hack/). Dit is voor mij ook wel weer een extra uitdaging omdat ik dit nog nooit gedaan heb, ik ben ook van plan om dit te gaan proberen. Ik denk dat het mijn ontwerp naar een hoger niveau zou tillen.
Eerst ga ik mij focussen op de styling van de menu items.


### Plaatsing menu items
Ik ben een beetje aan het spelen hoe ik een leuk alternatief voor de cirkel kan vinden voor de tekst. Ik vind onderstaand wel grappig maar de tekst overlapt elkaar helaas.
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/Screenshot%202022-03-02%20at%2014.28.56.png?raw=true)
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/Screenshot%202022-03-02%20at%2014.29.00.png?raw=true)