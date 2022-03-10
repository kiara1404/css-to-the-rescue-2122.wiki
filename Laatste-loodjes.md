Ik wilde eerst de checkbox hack doen maar toen kreeg ik de feedback dat het handiger is om radio button hack te gebruiken omdat ik wilde dat maar één menu item tegelijk kan uitklappen.
Met de code hieronder deed ik een soort verificatie om te kijken of de radio buttons uberhaubt werken. Dit was het geval dus dan kan ik door om te kijken of ik op een of andere manier ervoor kan zorgen dat een menu item wordt uitgeklapt wanneer deze 'gecheckt' is. Ik heb dit nog nooit gedaan, dus ik vind het erg spannend.

```css
section input[type='radio'] {
    width: 40px;
    height: 50px;
}

section input[type='radio']:checked{
    opacity: 0;
}
```

Mijn uitdaging is nu om ervoor te zorgen dat ik zonder classes het goede element kan aanspreken en aan de radio button kan linken.

Ik bedacht mij opeens dat de input in de HTML helemaal niet op dezelfde plek als het label hoeft te staan, door dit aan te passen en de goede selector te gebruiken, kwam opeens de geselecteerde menu item eruit.
#### Van dit 
```html
 <header>
                <label for='noshes'>
                    <h2><a>noshes</a></h2>
                </label>
                <input type='radio' name="menu" value="noshes" id='noshes'>
                <p>small dishes</p>
            </header>


```

#### Naar dit
```html
 <header>
                <label for='noshes'>
                    <h2><a>noshes</a></h2>
                </label>

                <p>small dishes</p>
            </header>

            <input type='radio' name="menu" value="noshes" id='noshes'>
```
#### CSS
```css
section input[type='radio']:checked + dl {
    opacity: 1;
    display: block;
}
```

Nu is het alleen nog een kwestie van weer de animaties toevoegen en de radiobutton niet meer zichtbaar maken en dit onderdeel is alweer gelukt!

### Print Style Sheet
Ik heb vandaag ook een print style sheet gemaakt. Dit was vrij lastig. Er gebeurde eerst echt helemaal niks, er waren geen vormpjes, kleuren of foto's. Toen kwam ik erachter  dat ik `Background graphics` uit had staan.    
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/img/Screenshot%202022-03-10%20at%2013.27.54.png?raw=true) 
1[](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/img/Screenshot%202022-03-10%20at%2013.28.04.png?raw=true) // foto hier met graphics

Ik wist voor de rest ook niet hoe de print style sheet in zijn werking ging. Zoals je hierboven kan zien, is het een grote chaos. Later kwam ik er dus achter dat de default print style sheet eigenlijk zoveel mogelijk jouw web styling probeert na te doen.     
Aangezien ik elementen heb verborgen, werd dit natuurlijk een chaotisch zooitje. Ik ben toen begonnen om de geometrische shapes die ik gemaakt had voor de achtergrond, weg te halen door `display: none` te gebruiken.

Daarna liep ik tegen het probleem aan dat het logo op elke pagina stond. Dit wil ik helemaal niet! Ik vroeg toen hulp aan Vasilis en die suggereerde dat het kan komen doordat het logo misschien `position: fixed` heeft. Dat was inderdaad het probleem.
Ook kwam ik erachter dat niet alle menu items zichtbaar waren doordat in mijn styling de `main` container een `overflow: hidden` heeft, dit kan de print style sheet dus overnemen. Alleen wil ik dit natuurlijk niet. 
hieronder de uiteindelijk code voor de print stylesheet met daaronder het eindresultaat!

```css

```

![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/img/Screenshot%202022-03-10%20at%2013.35.10.png?raw=true) 
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/img/Screenshot%202022-03-10%20at%2013.35.21.png?raw=true) zonder graphic