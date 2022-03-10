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