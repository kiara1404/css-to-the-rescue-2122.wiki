### Woensdag 16 februari 2022

Ik ben vandaag begonnen aan het maken van vormpjes met behulp van clip path. 

```css
/* triangle */
h1::after {
    clip-path: polygon(100% 80%, 0 80%, 50% 0);
    background-color: rgb(55, 108, 255);
    content: "";
    width: 9.3em;
    height: 6.5em;
    display: inline-block;
    mix-blend-mode: screen;
    margin: -5em 0 0 -4em;
    position: fixed;
    transform: rotate(180deg);

}
/* circle */
h1::before {
    clip-path: circle(50% at 50% 50%);
    background-color: rgb(255, 0, 0);
    content: "";
    width: 6.5em;
    height: 6.5em;
    display: inline-block;
    mix-blend-mode: screen;
    position: fixed;
    top: -1.1em;
    right: -1em;
    /* z-index: -111; */


}
```

Het was mij uiteindelijk gelukt om een hele coole landingspage te maken. Het enige probleem met het ontwerp hieronder is dat er helemaal geen plek is voor de menu items. 
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/Screenshot%202022-02-16%20at%2012.30.03.png?raw=true)
Ik wilde in eerste instantie het logo m.b.v. een knop en animatie naar de hoek linksboven willen verplaatsen. Alleen voor dit idee had ik toch nog #id nodig in de HTML en dit is niet de bedoeling.
Ik heb nu een andere aanpak, ik wil het logo standaard linksboven in de hoek met een shape op de achterkant. ( Zie hieronder )
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/Screenshot%202022-02-16%20at%2012.47.55.png?raw=true)

Het probleem hierbij is dat toen ik `position: fixed` op de header wilde zetten, de blendmode van de shape erachter verdween. Ook heb ik het probleem dat de vormpjes meeschalen met de h1, en elke keer op een andere plek zitten of de grootte weer anders is. Ze zijn ook nog neit responsive
