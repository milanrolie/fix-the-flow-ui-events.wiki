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


`function hihi() {`
  `rondje.classList.toggle('active')`
`}`

ik ben mij ervan bewust dat deze benamingen ontzettend slecht zijn hihi.



### Event 3
Het DBLclick event komt eigenlijke erg overeen met het click event, maar dan dubbel. De animatie die afspeelt op het moment dat je op de knop dubbel klikt is opgezet met keyframes in CSS.

`@keyframes jump {`
  `0% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
  `10% {`
    `transform: scale(1.1, 0.9) translateY(0);`
  `}`
  `30% {`
    `transform: scale(0.9, 1.1) translateY(-5rem) rotate(10deg);`
  `}`
  `50% {`
    `transform: scale(1.05, 0.95) translateY(0);`
  `}`
  `57% {`
    `transform: scale(1, 1) translateY(-0.5rem) rotate(-2deg);`
  `}`
  `64% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
  `100% {`
    `transform: scale(1, 1) translateY(0);`
  `}`
`}`



### Event 1



### Event 1



### Event 1



### Event 1


### Event 1


### Event 1


### Event 1
### Event 1


