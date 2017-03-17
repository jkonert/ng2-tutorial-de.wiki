## Direktiven
**Struktur-Direktiven** sind eine der 3 Unterarten von Direktiven. Bei den anderen beiden handelt es sich um **Attribut-Direktiven** und **Components**. Sie alle  dienen in Angular 2 dazu, auf jeweils unterschiedliche Art,  Manipulationen am DOM vorzunehmen.
Mittels dieser Manipulationen ist es möglich einzelne Elemente bzw. Gruppen von Elementen : 
- dem DOM hinzuzufügen bzw. aus diesem zu entfernen ( z.B. Anzeigen / Ausblenden der Details Ansicht eines Heros )
- in Ihrem Verhalten zu verändern ( z.B. enable oder disable eines Buttons)
- ein anderes Aussehen zu verpassen ( z.B. ändern der Farbe )

### Components
Im Unterschied zu den anderen beiden Direktivenarten, verfügen Sie über eigene Templates, welche HTML-Elemente enthalten, die ihrerseits wieder eigene Struktur- und/oder Attribut-Direktiven besitzen können. Components besitzen somit einen eigenen DOM-Tree, welcher durch Verwendung des jeweiligen _Selector-Tags_  in anderen Components wie ein ganz normales HTML-Tag eingefügt werden kann.

```typescript
import  { Component  } from '@angular/core';

@Component ({
   selector: 'my-app',
   template:  '<h1>{{name}} First Anuglar App</h1>'
})
export class AppComponent {
   name: string;

   constructor() {
      this.name = 'Our';
   }
}
```
![component](/uploads/8354194238dea4f6e333ab46a9bfa464/component.png)
![Komponenten in HTML Inspektoransicht](https://raw.githubusercontent.com/wiki/jkonert/ng2-tutorial-de/03strukturdirektiven/component.png)
--------------------------


### Attribut-Direktiven
Attribut-Direktiven lassen sich wie gewöhnliche HTML-Attribute in ein DOM-Element schreiben. Mit Ihnen lassen sich Verhalten und Aussehen von DOM-ELementen beeinflussen.  Im unteren Beispiel wird die Farbe des Elements bzw. der später angezeigten Schrift auf Rot gesetzt.
```html
<div [style.color]="'red'">Make Heros Super Again</div>
```

##### ngStyle
Beim gleichzeitigen Setzen von mehreren Style Attributen empfiehlt sich die Verwendung einer **ngStyle** Dirketive. 
```html
<div [ngStyle]="{'color': 'red', 'background' : 'green'}">Make Heros Super Again</div>
```

##### ngClass
Neben ngStyle gibt es auch noch **ngClass**. Mittels ngClass können einem Element CSS-Klassen hinzugefügt und entfernt werden.

```typescript
setClasses() {
  let classes =  {
    saveable: this.canSave,      // true
    modified: !this.isUnchanged, // false
    special: this.isSpecial,     // true
  };
  return classes;
}
```

```html
<div [ngClass]="setClasses()">This div is saveable and special</div>
```

##### Eigene Direktiven

Es ist auch möglich eigene Attribut-Dirketiven zu erstellen, wie im unteren Beispiel zu sehen ist. Wie auch im oberen Beispiel begnügen wir uns damit die Schriftfarbe auf rot zu setzen.
```typescript
import {Directive, ElementRef, Renderer} from '@angular/core';

@Directive({
    selector: '[redFont]'
})
export class RedFontDirective {
    constructor(el: ElementRef, renderer: Renderer) {
        // el.nativeElement.style.color = 'red';
        renderer.setElementStyle(el.nativeElement, 'color', 'red');
    }
}
```
Und so verwenden wir unsere Attribut-Direktive. Man beachte das Fehlen von umgebenden [  ] oder einer Zuweisung mittels = .
```html
<div redFont >Make Heros Super Again</div>
```

---



### Struktur-Direktiven


##### ngIf
Einer **ngIf** Direktive wird ein bestimmtes Attribut seiner Component zugewiesen. Die Direktive selbst steht in einem Element des Templates der entsprechenden Component. **\*ngIf** prüft, ob das zugewiesene Attribut einen Wert vom Typ _truthy_ oder _falsy_ enthält. Handelt es sich um einen _falsy_ Wert wird das entsprechende Element nicht in den DOM eingefügt bzw. aus diesem entfernt, sofern der Wert von _truthy_ zu _falsy_ geändert wird. Ist der Wert hingegen ein _truthy_, wird das enstprechende Element in den DOM eingefügt. Um_ falsy_ zu sein muss es entweder _null_, ein _leerer String_ (_""_), eine _Number_ mit dem Wert _0_ oder ein _Boolean_ mit dem Wert _false_. Alle anderen Werte sind vom Typ _truthy_.
Das Attribut _selectedHero_ wird in unserem Tutorial mit _null_ initialisiert. Demnach enthält es einen _falsy_ Wert. Durch das Voransetzen eines _!_ vor den Attributnamen wird der Wert negiert und somit zu _truthy_ umgewandelt. Sprich: Solange kein Hero ausgewählt wurde, wird uns die obere der beiden Sections angezeigt. Mit dem Auswählen eines Heros wird dieser dem Attribut _selectedHero_ zugewiesen. _selectedHero_ enthält somit nun einen _truthy_ Wert. Dies führt dazu, dass uns nun die untere der beiden Sections in den DOM eingefügt wird. Gleichzeitig wird die obere Section aus dem DOM entfernt, da _!selectedHero_ nun _falsy_ ist.

```html
<section *ngIf="!selectedHero">
  Bitte wähle einen Hero aus.
</section >

<section *ngIf="selectedHero">                
  <h2>{{selectedHero.name}} Details</h2>  
  <div>
    <label>Id: </label> {{selectedHero.id}} 
  </div>                
  <div>
    <label> Name: </label> <input ([ngModel])="selectedHero.name" placeholder="name">
  </div>      
  <div>
    <label> Weapon: </label> {{selectedHero.weapon}}
  </div>  
</section >
               
```

Des Weiteren ist zu beachten, dass die betroffenen Elemente nicht einfach mittels CSS "unsichtbar" gemacht werden, sondern tatsächlich aus dem DOM-Tree entfernt bzw. garnicht erst in den DOM-Tree eingehängt werden, wenn dem entsprechenden Attribut ein _falsy_ zugewiesen ist. Dies wirkt sich positiv auf Speicher- und Zeitperformance der App aus. 

##### ngFor
Im folgenden Beispiel exisitiert in unser Component, zu welcher der untenstehende Template-code gehört, ein Hero [ ] _heroes_. Um jeden Hero dieses Arrays samt seiner Attribute in Form einer Liste ausgeben zu können, bentötigen wir eine *ngFor Direktive, welche wir als "*ngFor="let hero of hereos" in das öffnende ```<li> ``` Tag schreiben. "let hero" erzeugt in eine lokale Varibale vom jeweiligen Typ des Arrays heroes. In unserem Fall also vom Typ Hero. *ngFor iteriert über _hereos [ ]_ und erzeugt im DOM für jeden Hero ein eigenes ```<li> ``` Element, in welchem die jeweiligen konkrete Werte von Name und Waffe angezeigt werden.

```html
<ul>
  <li *ngFor="let hero of hereos">
    <span class="heroName">
      {{hero .name}}
    </span>
    <span class="heroWeapon">
      {{hero.weapon}}
    </span>
  </li>
</ul>
```

Wenn wir zusätzlich die ```<li>``` Elemente nummerieren wollen, müssen wir **ngFor um "; trackBy:trackByHeroes" erweitern. Die Zahl wird automatisch am Beginn des innerHTMLs des ```<li>``` Element eingefügt, also noch vor {{hero.name}}. Unser Code sieht dann so aus:

```html
<ul>
  <li *ngFor="let hero of hereos; trackBy:trackByHeroes">
    <span class="heroName">
      {{hero .name}}
    </span>
    <span class="heroWeapon">
      {{hero.weapon}}
    </span>
  </li>
</ul>
```


Angenommen wir möchten nicht alle Heros, sondern nur die anzeigen, bei denen ein bestimmtes Attribut einen _truthy_ Wert entählt. Wir erweitern nun die Klasse _Hero_ um ein Attribut vom Typ _Boolean_, welches wir _showHero_ nennen. Wir beabsichtigen nun, nur die _Heros_ anzuzeigen, bei denen _showHero_ auf _true_ gesetzt. Hierfür müssen wir **ngFor** und **ngIf** kombinieren. Allerdings lassen sich nicht zwei Direktiven in das gleiche Element schreiben. Daher müssen wir beide Direktiven verschachteln und dabei ```<template>``` verwenden. Dabei ist eine andere Schreibweise für **ngFor** zu beachten.  Zum einen fehlt der sonst vorangstellte **\***, zum anderen folgt kein _=_ für eine Zuweisung . Außerdem sind _let_ und _hero_ durch einen Bindestrich verbunden. Desweiteren steht am Ende [ngForOf]="heroes".
Im nun folgenden```<li>``` Element wird die **ngIf** Direktive in der gewohnten Schreibweise platziert.

```html
<ul >             
  <template ngFor let-hero [ngForOf]="heroes"  >
     <li *ngIf="showHero">
       <span class="heroName">
         {{hero.name}}
      </span>
      <span class="heroWeapon">
        {{hero.weapon}}
      </span>
    </li> 
  </template>
 </ul>
```

Wann immer 2 *Strukturdirketiven verschiedenen Typs verschachteln werden sollen, muss auf die _Template_-Schreibweise zurückgegriffen werden. Siehe mehr dazu weiter unten.

##### ngSwitch
Mittels **ngSwitch** ist es möglich verschiedene vordefinierte Elemente bzw. Gruppen von Elemente in den DOM einzufügen bzw zu entfernen. 
Im unseren Fall ist _toDisplay_ ein String. Der Wert des Strings wird mit den verschiedenen Cases verglichen und der DOM beim Zutreffen eines Case um die entsprechenden Elemente erweitert.
```html
<div [ngSwitch]="toDisplay">

  <video *ngSwitchCase="video" src="...."></video>
                    
  <div *ngSwitchCase="button-panel">
    <button (click)="doSomething()">Click me!</button>
    <p>Random Paragaph</p>
    <button (click)="doSomethingElse()">Click me!</button>
  </div>
                       
  <table *ngSwitchCase="table">
    <tr>
      <td>Irgend ein Wert</td><td>Noch ein Wert</td>
    </tr>
    <tr>
      <td>Irgend ein Wert</td><td>Noch ein Wert</td>
    </tr>
  </table >
                      
  <iframe *ngSwitchCase="4" src="...."></iframe >
                        
  <p *ngSwitchDefault>Wenn du mich siehst, ist irgendetwas schiefgegangen</p>
                        
</div>
```


#### Templateschreibweise
Angular2 lässt für das Einbinden von Struktur-Direktiven verschiedene Schreibweisen. Für **ngIf** und **ngFor** existieren je 3. Wobei die jeweils oberste die einfachste und uns bereits vertrauteste ist. Beim Compilieren wandelt der Compiler die Schreibweise von der jeweils ersten zur Schreibweise mit ```<template>``` Elementen um.

**ngIf**
```html
<section *ngIf="selectedHero"> {{selectedHero.name}}</section>
```

```html
<section template="ngIf:selectedHero"> {{selectedHero.name}}</section>
```

```html
<template [ngIf]="selectedHero"> 
   <section> {{selectedHero.name}}</section>
</template>
```


**ngFor**
```html
<li *ngFor="let hero of hereos"> {{hero.name}}</li>
```

```html
<li template="ngFor let hero of hereos">{{hero.name}}</li>
```

```html
<template ngFor let-hero [ngFor]="heroes"> 
   <li>{{hero.name}}</li>
</template>
```

**ngSwitch** 
Unser obiges **ngSwitch** Beispiel - welches aus Gründen der Übersichtlichkeit hier nicht nochmal aufgeführt wird - sähe in Templateschreibweise wie folgt aus. Man beachte dabei das *ngSwitchCase zu [ngSwitchCase] geändert wird und  *ngSwitchDefault zu ngSwitchDefault ( auf den \* wird verzichtet )

```html
<div [ngSwitch]="toDisplay">

  <template [ngSwitchCase]="video" >
    <video src="...."></video>
  </template>
                    
  <template [ngSwitchCase]="button-panel">
    <div>
      <button (click)="doSomething()">Click me!</button>
      <p>Random Paragaph</p>
      <button (click)="doSomethingElse()">Click me!</button>
    </div>
  </template>
  
  <template [ngSwitchCase]="table">                       
    <table>
      <tr>
        <td>Irgend ein Wert</td><td>Noch ein Wert</td>
      </tr>
      <tr>
        <td>Irgend ein Wert</td><td>Noch ein Wert</td>
      </tr>
    </table >
  </template>

  <template [ngSwitchCase]="iframe">                     
    <iframe  src="...."></iframe >
  </template>
    
  <template ngSwitchDefault>                        
    <p >Wenn du mich siehst, ist irgendetwas schiefgegangen</p>
  </template> 
                       
</div>
```

## Links
https://angular.io/docs/ts/latest/guide/attribute-directives.html
https://angular.io/docs/ts/latest/guide/structural-directives.html
https://angular.io/docs/ts/latest/guide/template-syntax.html