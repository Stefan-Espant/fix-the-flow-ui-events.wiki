<img width="1512" alt="Schermafbeelding 2022-12-13 om 09 51 53" src="https://user-images.githubusercontent.com/89298385/207270769-70927ab7-579a-45ae-ad28-483af58574b0.png">

[Ga naar de live site](https://stefan-espant.github.io/fix-the-flow-ui-events/)

<img width="400" alt="Schermafbeelding 2022-12-13 om 12 53 11" src="https://user-images.githubusercontent.com/89298385/207311329-b97886b5-bde6-42cf-ba25-15ccae110d42.png"><br>
Eerst had ik genoteerd welke events in Javascript mogelijk zijn. Net als alle animations in css.
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 53 24" src="https://user-images.githubusercontent.com/89298385/207311341-a5b08c45-aebf-46cb-a82d-e249bb3cd625.png"><br>
De eerste interactie had een animatie dat de `a` tag verkleinde. Deze wordt geactiveerd door enkel klikken. 
Zo ziet dat er in `css` en `javascript` eruit.

```css
@keyframes shrink {
  0%{
    transform: scale(1.0);
  }

  66% {
    transform: scale(0.6);
  }

  80% {
    transform: scale(1.2);
  }

  100%{
    transform: scale(1.0);
  }
}
```
```js
frontend.addEventListener('click', shrinkhandler)

function shrinkhandler() {
  frontend.classList.toggle('shrink')
}
```


<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 53 40" src="https://user-images.githubusercontent.com/89298385/207311347-02eabecd-f96f-4b82-9fed-880f2d7c7f12.png"><br>
Het tweede effect was een springende functie met een `duration` van 0.2s waardoor de link hyperactief lijkt.
Deze wordt geactiveerd door dubbel te klikken. 

```css
@keyframes hyper {
  0%{
    transform: translateY(0);
  }

  33% {
    transform: translateY(-1em);
  }

  50% {
    transform: translateY(0.5em);
  }

  66% {
    transform: translateY(-2em);
  }

  80% {
    transform: translateY(0.5em);
  }

  100%{
    transform: translateY(0);
  }
}
```
```js
design.addEventListener('dblclick', hyperhandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 53 48" src="https://user-images.githubusercontent.com/89298385/207311350-fd04fbf7-b508-43b2-81fc-554b46f5178b.png"><br>
De derde interactie is een `mouseover` event. Dit is vergelijkbaar met een hover in css. De reactie daarop is een rotatie van de link. 

```css
@keyframes spinning {
  0% {
    transform: rotate(0deg);
  }

  33% {
    transform: rotate(180deg);
  }

  66% {
    transform: rotate(360deg);
  }

  100% {
    transform: rotate(0deg);
  }
}
```
```js
and.addEventListener('mouseover', spinninghandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 53 55" src="https://user-images.githubusercontent.com/89298385/207311354-0e14f1de-33ea-4a71-b4a0-c61351170f10.png"><br>
Het vierde element wilde ik een trigger effect geven. Dus snel horizontaal schudden en rood branden. Dit zou geactiveerd worden door middel van een `mouseout` event in Javascript.
Zo had ik dat gerealiseerd:

```css
  animation-name: triggered;
  animation-duration: 0.2s;
  color: var(--highlight-angry);
  border: var(--line) solid var(--highlight-angry);
```
```js
development.addEventListener('mouseout', triggerhandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 02" src="https://user-images.githubusercontent.com/89298385/207311357-c7410a24-0832-4de5-a493-6b22eed91f0d.png"><br>
Dit element kreeg een disco effect. Zo werd de tekst en de `border` wit en veranderde de kleuren per frame. Het `a` element reageert op een `mouseenter` event.

```css
.disco { 
  color: var(--primary);
  border: var(--line) solid var(--primary);
}

@keyframes disco {
  0% {
    background-color: red;
    transform: translate(0em, 0em);
  }

  10% {
    background-color: orange;  
    transform: translate(0.5em, 0.5em) rotate(10deg);
  }

  33% {
    background-color: turquoise;
    transform: translate(-0.5em, -0.5em);
  }

  66% {
    background-color: dodgerblue;
    transform: translate(0.5em, 0.5em);
    transform: translate(0.5em, 0.5em) rotate(-20deg);
  }

  80% {
    background-color: violet;
    transform: translate(-0.5em, -0.5em);
  }

  100% {
    background-color: red;
    transform: translate(0em, 0em);
  }
}
```
```js
sprintVijf.addEventListener('mouseenter', discohandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 11" src="https://user-images.githubusercontent.com/89298385/207311364-e4d644dc-3e67-41b6-99bb-ca36f8cb0f03.png"><br>
De zesde interactie was een schommel effect bij een drag of sleep event. De schommel begint linksboven, vervolgens naar rechts, weer links en weer op zijn plaats.

```css
@keyframes swing {
  0% {
    transform: translateX(0em) translateY(0em) rotate(0deg);
  }

  40%{
    transform: translateX(-1em)  translateY(-1em) rotate(60deg);
  }

  50% {
    transform: translateX(0em)  translateY(-0.5em) rotate(0deg);
  }

  60% {
    transform: translateX(1em)  translateY(-1em) rotate(-60deg);
  }

  70% {
    transform: translateX(0em)  translateY(-0.5em) rotate(0deg);
  }

  80% {
    transform: translateX(-1em)  translateY(-1em)  rotate(60deg);
  }

  90% {
    transform: translateX(0em) translateY(0em) rotate(0deg);
  }
}
```
```js
fix.addEventListener('drag', swinghandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 24" src="https://user-images.githubusercontent.com/89298385/207311367-4b8d1e82-7015-4a5e-b84d-2e657acedf05.png"><br>
Het zevende effect was een fade effect waarbij de `a` tag naar boven fade en beneden te voorschijn komt. De interaction wordt aangeroepen door een `keydown` effect. Zodra de gebruiker op een toets klikt, animeert het geheel.

```css
@keyframes fade-up {
  0% {
    transform: translateY(0em);
    opacity: 1;
  }

  33% {
    transform: translateY(-1em);
    opacity: 0;
  }

  66% {
    transform: translateY(1em);
    opacity: 0;
  }

  100% {
    transform: translateY(0em);
    opacity: 1;
  }

}
```
```js
the.addEventListener('keydown', fadeUphandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 32" src="https://user-images.githubusercontent.com/89298385/207311372-edc11069-44b9-49fd-a171-94bd87814cd6.png"><br>
Het achtste element had ik een wapper effect gegeven. Door middel van een scroll effect met je muiswiel `wheel` gaat het element wapperen.

```css

@keyframes flutter {
  0% {
    transform: rotateX(0);
  }

  33% {
    transform: rotateX(45deg) rotateY(10deg);
  }

  66% {
    transform: rotateX(45deg) rotateY(50deg);
  }

  80% {
    transform: rotateX(50deg) rotateY(-10deg);
  }

  100% {
    transform: rotateX(0);
  }

}
```
```js
flow.addEventListener('wheel', flutterhandler)
```

<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 37" src="https://user-images.githubusercontent.com/89298385/207311377-4161041a-b863-4e54-9fd0-01445b440b93.png"><br>
De negende interactie had een knijp effect dankzij een `mouseup` effect.

```css
@keyframes squeeze {
  0%, 100% {
    transform: scaleX(1);
  }

  10% {
    transform: scaleX(0.6);
  }

  66% {
    transform: scaleX(1.2);
  }

}
```
```js
user.addEventListener('mouseup', squeezehandler)
```
<br>
<img width="540" alt="Schermafbeelding 2022-12-13 om 12 54 43" src="https://user-images.githubusercontent.com/89298385/207311381-f8c853f4-64fc-452b-95c1-a0a54cdf9b94.png"><br>
Tot slot had ik bij het laatste element een pingpong effect gegeven. 
Ik heb gebruik gemaakt van een `mousemove` effect waardoor het element de randen van de viewport opzoekt. 

```css
@keyframes flash {
  0% {
    transform: translateX(0);
  }

  33% {
    transform: translateX(100vw);
  }

  66% {
    transform: translateX(-100vw); 
  }

  100% {
    transform: translateX(0); 
  }
}
```
```js
interface.addEventListener('mousemove', flashhandler)
```
