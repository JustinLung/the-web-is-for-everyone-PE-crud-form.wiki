**Tijdens het maken van deze deeltaak, ben ik gaan onderzoeken wat voor technieken mogelijk zijn om mijn CRUD Form (Create, Read, Update & Delete) enhanced te maken. Hierbij heb ik onderzocht wat verschillende browsers kunnen. Met behulp van [caniuse.com](https://caniuse.com/), heb ik onderzocht wat voor technieken mogelijk zijn.**

## 🎉 HTML
Als eerst waar ik bezig ben geweest, was het uitvinden van bepaalde HTML elementen die voor elke browser ondersteund is. De HTML-tags die ik heb gebruikt: 

- Form (48.57%% ondersteund waarvan de rest niet weet, of het wordt ondersteund)
- Fieldset (48.57% ondersteund waarvan de rest niet weet, of het wordt ondersteund)
- Input (66.68% ondersteund waarvan de rest niet weet, of het wordt ondersteund)
- Button (48.57% ondersteund waarvan de rest niet weet, of het wordt ondersteund)
- P (50.43% ondersteund waarvan de rest niet weet, of het wordt ondersteund)
- Label (48.57% ondersteund waarvan de rest niet weet, of het wordt ondersteund)

<img src="https://github.com/JustinLung/the-web-is-for-everyone-PE-crud-form/blob/main/docs/layer-1-html.png?raw=true" alt="HTML Layer" width="400"> 

Tijdens mijn onderzoek op Can I Use, ben ik erachter gekomen dat er bepaalde input types niet worden gesupport op bepaalde browsers. Denk hierbij aan: 

- IE 6-9
- Firefox 2 - 3.6
- Opera 10.1

Verder ben ik erachter gekomen met behulp van Can I Use, dat de "defer" attribute niet overal wordt gesupport. Hierdoor heb ik mijn script tag onderaan mijn HTML-bestand gezet, zodat de HTML eerder laad dan de Javascript.

Defer wordt niet ondersteund op:
- Firefox: 2-3
- Chrome: 4-7
- Safari: 3.1-4
- Opera: 10-12.1
- Safari On Ios: 3.2-4.3
- Opera Mini: All
- Android Browser 2.1-2.3
- Opera Mobile 12-12.1

## 🚀 CSS
Verder wilde ik gebruik maken van display flex. Echter wordt flex niet goed ondersteund op de meeste browsers. Denk hierbij aan:
- IE 6-9
- Opera 10-11.5
- Opera Mobile 12

Zelf heb ik er voor gekozen om met margin's te werken, zodat ik deze problemen kan vermijden. 

``` css

main {
 text-align: center;
}

form {
 margin: auto;
{
```

CSS Properties die niet goed worden ondersteund op andere browsers: 

> Border-radius
- IE: 6-8
- Opera: 10.1
- Opera Mini: All

> Outline
- IE: 6-7

> Transition
- IE: 6-9 
- Firefox: 2-3.6
- Opera: 10.1

> :root
- IE: 6-8
- Android Browser: 2.1-4.4.4
- Opera Mobile: 12-12.1

## 😁 Javascript
Er zijn een aantal browsers die sommige technieken niet goed ondersteunen. 
Denk hierbij aan de fetch(), querySelector, addEventListener

> Fetch
- IE: 6-11
- Edge: 12-13
- Firefox: 2-38
- Chrome: 4-39
- Safari: 3.1-10
- Opera: 10-26
- Safari on iOS: 3.2-10.2
- Opera Mini: All
- Android Browser: 2.1-4.4.4
- Opera Mobile: 12-12.1

Echter is er bij de FetchAPI voor veel browsers niet goed ondersteund. Hiervoor heb ik een oplossing bedacht om een feature detection in te bouwen in client-side JavaScript.

```js

  if (window.fetch) {
  // Maak gebruik van Fetch
  } else {
  // Andere manier om een request te doen (XHR)
  }

```

Verder, als JavaScript uit staat, kan de applicatie nog steeds gedraaid worden met behulp van de server. Hiervoor is er een node back-end gebouwd, waarbij er nog steeds get/post request gedaan kunnen worden.

> querySelector/querySelectorAll
- IE: 6-7
- Firefox: 2-3

Er zijn een aantal browsers waar de querySelector niet wordt ondersteund. Hiervoor is de oplossing om een getElementById te gebruiken, zodat dit voor elke browser werkt.

> let Keyword
- IE: 6-10
- Firefox: 2-43
- Chrome: 4-40
- Safari: 3.1-9.1
- Opera: 10-12.1
- Opera: 15-27
- Safari on iOS: 3.2-9.3
- Opera Mini: All
- Android Browser: 2.1-4.4.4
- Opera Mobile: 12-12.1

De oplossing voor het niet gebruiken van een let keyword, is het gebruik maken van `var`

> addEventListener
- IE: 6-8

De oplossing voor het de addEventListener, is de `onclick` event handler.

