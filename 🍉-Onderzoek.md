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

Zelf heb ik de oplossing gevonden om met margin's te werken. 

``` css

main {
 text-align: center;
}

form {
 margin: auto;
{
```
## 😁 JS

