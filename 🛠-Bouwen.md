## Het begin
Het eerste waar ik mee ben begonnen toen ik ging bouwen was het bedenken van hoe ik de website wou indelen. Ik had het idee dat ik alle content in een soort blok wou hebben in het midden van de website. Hiervoor heb ik dus ook een section aangemaakt waar alles in komt te staan. In deze section heb ik een grid gemaakt voor alle losse onderdelen die er in komen te staan. En in die grid layout gebruik ik weer flex om alles te positioneren.

***

## De loading state
Voor de loading state heb ik een aparte div aangemaakt met alleen een image er in:
```ejs
    <div id="loading-state">
        <img src="https://www.fivespark.com/hubfs/Fivespark_Oct_2022/Images/star-yellow.svg" width="20%">
    </div>
```
Ik heb deze image ook gelijk een width attribute gegeven om te voorkomen dat die gaat schudden als ik de pagina ververs.

Vervolgens heb ik in css op deze div een display block gezet, en op de rest van de content een display none:

```css
#loading-state {
    display: flex;
    justify-content: center;
    align-items: center;
    /* Added to vertically center the image */
    height: 100vh;
    /* Added to fill the entire viewport height */
}

#loading-state img {
    position: fixed;
    z-index: 100;
    width: 160px;
    height: 160px;
    animation: loading-animation 1.5s ease-in-out 0s infinite alternate;
}

.contract-area {
    display: none;
    background: rgba(255, 255, 255, 0.3);
    border-radius: 16px;
    box-shadow: 0 4px 30px rgba(0, 0, 0, 0.2);
    backdrop-filter: blur(5.9px);
    -webkit-backdrop-filter: blur(5.9px);
    margin: 4rem;
    padding: 2rem;
}
```

Ook heb ik een animatie gemaakt zodat het logo draait in plaats van dat die stil staat, dit heb ik gedaan met @keyframes. Gelukkig heb ik hier al vaker mee gewerkt dus kon ik wel een beetje bedenken hoe ik het er uit wou hebben zien en wat het moest doen. Ik ben uiteindelijk gegaan voor een hele simpele draai waarbij die eerst niet te zien is en vervolgens zichtbaar wordt terwijl die draait en dan weer terug draait en weer vervaagd. Dit heb ik gedaan met rotate en opacity:

```css
@keyframes loading-animation {
    0% {
        transform: rotate(0);
        opacity: 0;
    }

    100% {
        transform: rotate(360deg);
        opacity: 1;
    }
}
````

Om te zorgen dat dit logo verdwijnt na een aantal seconden zodat de content tevoorschijn kan komen heb ik JavaScript gebruikt, dit was voor mij nog wel nieuw maar gelukkig kon ik op een vrij simpele manier er voor zorgen dat dit toch werkte. Ik heb namelijk gezorgd dat er na 3 seconde (wanneer de animatie afgelopen is) op de class van de img een display none wordt gezet zodat die verdwijnt en juist op de class van de content een display block zodat die juist tevoorschijn komt:

```js
var loader = document.getElementById("loading-state");
var content = document.getElementsByClassName("contract-area")[0];

window.addEventListener("load", function(){
    setTimeout(function(){
        loader.style.display = "none";
    }, 3000); // 3000 milliseconds = 3 seconds
});

window.addEventListener("load", function(){
    setTimeout(function(){
        content.style.display = "block";
    }, 3050); // 3000 milliseconds = 3 seconds
});
```

***

## De content

![image](https://github.com/SanHont/proof-of-concept-fivespark/assets/112860052/a28759fd-473d-4f92-8b4d-d45a22507603)
