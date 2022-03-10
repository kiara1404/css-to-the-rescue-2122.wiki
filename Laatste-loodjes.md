Ik wilde eerst de checkbox hack doen maar toen kreeg ik de feedback dat het handiger is om radio button hack te gebruiken omdat ik wilde dat maar één menu item tegelijk kan uitklappen.

```css
section input[type='radio'] {
    width: 40px;
    height: 50px;
}

section input[type='radio']:checked{
    opacity: 0;
}
```