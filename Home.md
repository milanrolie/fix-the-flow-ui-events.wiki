## UI events
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/214007589-73793136-5ae6-402c-ae14-7478579fe6de.png">



## Schetsten
![Untitled_Artwork](https://user-images.githubusercontent.com/112857190/214005456-7d707a5a-8e30-4727-9d6f-b37a8c80996a.jpg)


### Event 1
Het eerste event is erg simpel, het is namelijk het click event. Met dit event wilde graag een class toggelen die op een element kwam te staan.

`.bye.active {`
  `animation-name: "bye";`
  `left: 100%;`
`}`

de positie van het element staat links naast de viewport en wordt door te klikken naar rechts geanimeerd.

### Event 2
Bij event 2 heb ik de eventlistener "mouseover" gebruikt. Ik heb hierbij ongeveer hetzelfde geannimeerd als bij event 1 alleen heb ik hierbij een afbeelding gebruikt. 

`let haha = document.querySelector('a:nth-of-type(2)')`

`let rondje = document.querySelector('.hihi')`

`haha.addEventListener('mouseover', hihi)`


`function hihi() {
  rondje.classList.toggle('active')
}`

ik ben mij ervan bewust dat deze benamingen ontzettend slecht zijn hihi.



### Event 3
Het DBLclick event komt eigenlijke erg overeen met het click event, maar dan dubbel. De animatie die afspeelt op het moment dat je op de knop dubbel klikt is opgezet met keyframes in CSS.

`@keyframes jump {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  10% {
    transform: scale(1.1, 0.9) translateY(0);
  }
  30% {
    transform: scale(0.9, 1.1) translateY(-5rem) rotate(10deg);
  }
  50% {
    transform: scale(1.05, 0.95) translateY(0);
  }
  57% {
    transform: scale(1, 1) translateY(-0.5rem) rotate(-2deg);
  }
  64% {
    transform: scale(1, 1) translateY(0);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }
}`

### Event 4
Mouseleave is een event dat afspeelt als de muis het element verlaat. Ik heb bij dit event net als in event 3 keyframes gebruikt om de animatie te laten afspelen. Op het moment dat de muis het element verlaat veranderd het knopje in een disco.


### Event 5
Keydown is een event die voorkomt als je een toets indrukt op je toetsenbord. Het is wel belangrijk dat de focus op het element zit als de toets ingedrukt wordt. Het geanimeerde element gaat helemaal gek doen op het moment dat een toets is ingedrukt. 

`@keyframes getbig {
  0% {
  transform: scale(200);  }
  10% {
background-color: red;  }
  30% {
background-color: hotpink;  }
  50% {
background-color: peachpuff;  }
  57% {
background-color: antiquewhite;  }
  64% {
background-color: chartreuse;  }
  100% {
background-color: darkseagreen;  }
}`

### Event 6
Dit event heeft het FOCUS element. Als je met een tab over het element gaat begint de animatie. 

### Event 7, 8, 9 en 10

Deze events heb ik samen gevoegd omdat deze met zijn alle samen de pagina hotpink maken. Door de 'geheime' combinaties te vinden in de code kun je de achtergrond aanpassen. 

#### Copy
`fillLeft.addEventListener('copy', fromLeft)`

Dit event gaat pas af als de tekst geselecteerd is en gekopieerd wordt. Ik kan mij goed voorstellen dat deze listener heel handig toegepast kan worden op vele websites, gecombineerd met een click kun je dan een leuke pop-up krijgen over dat je iets gekopieerd hebt. 

#### Drag
Als je een item pakt met je muis kun je deze verslepen in je browser. Dit event heb ik gebruikt om de bovenkant van hotpink in te laten vliegen. Als je dit element pakt en over het volgende element sleept pak je allebei de hotpink achtergronden.

#### Blur
Blur gebeurt als de focus van een element verdwijnt, je kunt dit zien als een mouseleave maar dan voor tabelementen. 





