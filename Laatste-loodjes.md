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