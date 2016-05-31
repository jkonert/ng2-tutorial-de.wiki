# 03 Data Binding und Direktiven


## Inhalt
- [Was ist Data Binding](#was-ist-data-binding)
- [One Way](#one-way-binding)
- [To Way](#to-way-binding) 
- [Event Binding](#event-binding)
- [One Time](#one-time-binding)



## Was ist Data Binding
Data Binding ist das Verknüpfen und Synchronisieren einer Datenquell emit einem Daten Konsumenten. Wann immer ein User Veränderbare Daten angezeigt bekommt, muss man sich um deren Aktualisierung kümmern.   
![databinding](https://angular.io/resources/images/devguide/architecture/databinding.png)  
Im Angular Kontext bedeutet das für uns den Zusammenhang zwischen einer `Component` (Daten im Speicher) und einem `template` (Darstellung im DOM) herzustellen. Angular enthält ein Mächtiges Data Binding Framework und bietet mehrere [Möglichkeiten für Bindings](https://angular.io/docs/ts/latest/guide/glossary.html#data-binding).

### One Way Binding
![one way binding](http://vojtajina.github.io/ng-slides/2011-09-23-web-expo/img/one-way-db.png)
Daten werden nur in eine richtung Aktualisiert. Also Entweder aus der Component ins DOM oder umgekehrt.

```javascript
template:
<hero-detail [hero]="selectedHero"></hero-detail> // property binding
<div>{{hero.name}}</div> // interpolation
<div (click)="selectHero(hero)"></div> // event binding
```
- [**property binding**](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#property-binding)
- [**interpolation**](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#interpolation) Wird intern in Property Binding übersetzt und dient der Leserlichkeit. Generell Wertet Angular alle Ausdrücke innerhalb eines Templates aus dei von doppelt geschweiften Klammern umgeben sind. 
- [**event binding**](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#event-binding) Ermöglicht es auf Events mit eigenen Funktionen zu reagieren.

### To Way Binding
![to way binding](http://vojtajina.github.io/ng-slides/2011-09-23-web-expo/img/two-way-db.png)
Ermöglicht Datenfluss in Beide richtungen zwischen DOM repräsentation und Speicher.
Es Stellt die Kombination aus Data und Event Binding dar, wie auch in der Syntax angedeutet.
Daten werden bei Änderungen im Model und View jeweils auf der gegenseite mit Aktualisiert.
```javascript
template:
<input [(ngModel)]="hero.name">
```
Two Way Binding wird von der Angulareigenen `ngModel` Direktive implementiert.

### Event Binding
Um eigene Funktionalität bei bestimmten Events auszuführen gibt es Event Binding.
```javascript
template:
<li *ngFor="let hero of heroes" (click)="onSelect(hero)">
    <span class="badge">{{hero.id}}</span> {{hero.name}}
</li>

onSelect(hero: Hero) { this.selectedHero = hero; }
```

### One Time Binding
Bei anderen Formen des Data Bindings prüft Angular in jedem "digest loop" auf änderungen die es zu synchronisieren gilt. Hingeben wird beim one time binding nach dem  ersten erfolgreichen synchronisation mit der Datenquelle damit aufgehört.
[onInit](https://angular.io/docs/ts/latest/tutorial/toh-pt4.html#!#oninit)

---
## Direktive
sind annotation im Quellcode für weitere Verarbeitung. Angular nutzt aus das HTML-Interpreter unbekannte Elemente und Attribute ignorieren. Wenn Angular so eine Annotation im Code findet instanziert es die dazugehörige Direktiv Klasse. Dadurch können Entwickler eigene Markup funktionalitäten implementieren.
Angular Direktiven sind im `ng-namespace`
- componenten
- attribut direktiven
- struktur direktiven
