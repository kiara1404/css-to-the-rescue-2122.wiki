Vandaag heb ik mij bezig gehouden met de responsiveness van mijn applicatie. Ik heb verschillende media queries toegevoegd wat ervoor zorgt dat voor verschillende devices mijn app nog steeds goed eruit ziet. Dit lijkt voor menig developer waarschijnlijk easy peasy maar ik wil heb mij bezig gehouden met alle kleine details wat ervoor zorgde dat ik hier zeker een aantal uren zoet mee was.

Ook heb ik animaties aan de hover stat toegevoegd. Per format zijn er verschillende animaties. Hieronder zie je hoe de animatie eruit ziet op desktop:      
![](https://github.com/kiara1404/css-to-the-rescue-2122/blob/main/wiki/screencap_css.gif?raw=true)

```css
/* RESPONSIVE */
/*MAX 600 PX*/
@media only screen and (max-width: 600px) {

   
    h1{
        font-size: 2.5em;
        margin: 1em 0 0 1.5em;

    }

    h1::after {
        width: 4em;
        position: fixed;
        top: 0;
        left: 0;
        height: 4em;
        margin: 0 0 0 20px;
        transform: rotate(90deg);
   
    }


    main section {
        transform: rotate(0);
        width: 300px;
        text-align: center;
    
    }
    
    main section > dl::before{
        width: 200px;
        height: 200px;
        margin: -5em 0 0 -4em;
    }
    main section h2{
        font-size: 2em;
        padding: 10px;
        
    }
    main section header p{
        font-size: 1em;
    }

    body > header {
        height: 170px;
        z-index: 999;
    }
    header:nth-child(2) section p  {
        font-size: 1em;
        margin: 0.5em 0 0 4em;
    }
    
    main {
    width: 100vw;
    height: 80vh;  
    flex-wrap: wrap;
    overflow-y: scroll;
    
    }

    main section dl > div{
        width: 230px;
        font-size: 0.8em;
        padding: 10px;
        height: auto;
        
    } 


}

/*MIN 600 PX*/
@media only screen and (min-width: 600px) {
    main {
        flex-wrap: wrap;
        width: 85vw;
        margin: 0 auto;
    }
    main section {
        transform: rotate(0);
        width: 350px;
        
    }
    body > header {
        z-index: 99;
    }
}
/*MIN 768 PX*/
@media only screen and (min-width: 768px){
        main {
        flex-wrap: wrap;
        margin: 40px auto;
        overflow: scroll;
        height: 65vh;
    }
    main section {
        transform: rotate(0);
        
    }
        body > header {
        height: 30vh;
        z-index: 999;
    }
}

/*MIN 1750 PX*/
@media only screen and (min-width: 1750px){
    main  {
    display: flex;
    width: 80vw;
    height: 80vh;
    justify-content: center;
    flex-wrap: nowrap;
    font-family: Arial, Helvetica, sans-serif;
    overflow: visible;
    margin: -20px 0 0 50px;
     
    }

    main section  {
    width: 400px;
    margin-top: 30px;
    margin-bottom: 30px;
    transform: rotate(45deg);
    
    }




    main section > dl::before{
        margin-left:30px ;
    }
    main section:hover{
        animation: open 1s ;
        animation-fill-mode: forwards;
    }
    @keyframes open {
        
        to{
            transform: rotate(0);
            margin-left: 300px;
        }
        
    }
}


```
