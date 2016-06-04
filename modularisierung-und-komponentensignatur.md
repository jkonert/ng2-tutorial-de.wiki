# Modularisierung und Komponentensignatur

## Inhalt:
- [Modularisierung](#modularisierung)
- [Import/Export Komponenten](#importexport-komponenten)
- [@Input](#input)
- [@Output](#output)
- [Kommunikation zwischen Komponenten](#kommunikation-zwischen-komponenten)
-- [Input Setter](#input-setter-4adf5b4f2eb5556e08980cb2cfc4024b9c859408)

## Modularisierung: 

Modularisierung ist ein Prinzip, nach dem viele Systeme entwickelt werden. Die Idee besteht darin, ein komplexeres System nach dem Baukastenprinzip aus Einzelbausteinen zusammenzusetzen. Quelle: http://www.inf-schule.de/modellierung/ooppython/bank/modularisierung/konzept_modularisierung

## Import/Export Komponenten

Klassen bzw Komponenten können exportiert und importiert werden, um so eine Modularisierung umzusetzen.

```javascript
import { Component, Input } from '@angular/core';

import { Hero } from './hero';   //Import der Klasse Hero

@Component({
  ...
})
//Export der Klasse HeroDetailComponent um sie in einer anderen Komponente nutzen zu können
export class HeroDetailComponent { 
      @Input()
      hero: Hero; //Nutzung der Hero Klasse
}
```
[hero-detail.component.ts](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/blob/1319e42b89cf527c136d0454ef904df80ea87bd1/app/hero-detail.component.ts)
```javascript
//Export der Klasse Hero
export class Hero { 
      id: number;
      name: string;
}
```
[hero.ts](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/blob/1319e42b89cf527c136d0454ef904df80ea87bd1/app/Hero.ts)

## @Input

Der Decorator @Input zum binden von Komponenten nötig. (ohne treten Errors auf)
Angular unterscheidet zwischen Sourcen und Targets:
- Sourcen stehen bei Templateausdrücken hinter dem "="
- Targets stehen vor dem "=" in "[]"

```html
<!-- [myHighlight] ist ein Target-->
<!--"color" ist eine Source-->
<p [myHighlight]="color">Highlight me!</p>
```

## @Output

Mit Hilfe des @Output Decorator kann einer Parentkomponente ein Event übergeben, welches Daten beinhalten kann.
@Output muss genauso wie @Input inportiert werden. Um ein Event zu schreiben braucht man auch einen [EventEmitter](https://angular.io/docs/ts/latest/api/core/index/EventEmitter-class.html), welcher auch importiert werden muss. Beide Klassen befinden sich im angular/core. 

ChildComponent:
```javascript
import {Component, Output, EventEmitter} from "@angular/core";

@Component({
    selector: 'output',
    template: `
     <button (click)="sendeString()">Klick Mich!</button>
   `
})
export class OutputComponent {
    daten:string = 'test';
    @Output() datenSenden = new EventEmitter();

    sendeString() {
        this.datenSenden.emit(this.daten);
    }
}
```
ParentComponent:
```javascript
import {Component} from "@angular/core";
import {OutputComponent} from "./output.componente";

@Component({
    selector: 'my-app',
    template:`
        <output (datenSenden)="datenEmpfangen($event)"></output>
  `,
    directives: [OutputComponent]
})
export class AppComponent {
    datenEmpfangen($event){
        console.log($event);
    }
}
```

## Kommunikation zwischen Komponenten

es gibt verschiedene Wege der Kommunikation zwischen Komponenten in Angular 2:
- [Input binding (siehe HeroDetailKomponent)](#Import/Export Komponenten)
- [Input Setter](#input-setter-4adf5b4f2eb5556e08980cb2cfc4024b9c859408)

## Input Setter (4adf5b4f2eb5556e08980cb2cfc4024b9c859408)

Mit dem Input Setter können die ankommenden Daten nochmal manipuliert bzw gesetzt werden.

```javascript
import { Component, Input } from 'angular2/core';
 
 @Component({
     selector: 'name-child',
     template: `
     <input value="{{name}}" placeholder="name">
   `
 })
//Setter bekommt eingegeben Namen und löscht überflüssig Leerzeichen raus oder wenn nix gesetzt ist wird <no name set> als name gesetzt
 export class NameComponent {
     _name: string = '<no name set>';
     @Input()
    
     set name(name: string) {
         this._name = (name && name.trim()) || '<no name set>';
	
     }
     get name() { return this._name; }
     
 }
```
[name.component.ts](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/blob/7f65cc30156aa3f26151f737df76b96234d2afd7/app/name.component.ts)

Folgende Links führen direkt zur Angular 2 Dokumentation
- [ngOnChanges](https://angular.io/docs/ts/latest/cookbook/component-communication.html#!#parent-to-child-on-changes)
- [Parent wartet auf Child-Event](https://angular.io/docs/ts/latest/cookbook/component-communication.html#!#child-to-parent)
- [Kommunikation über lokale Variable](https://angular.io/docs/ts/latest/cookbook/component-communication.html#!#parent-to-child-local-var)
- [Kommunikation über @ViewChild](https://angular.io/docs/ts/latest/cookbook/component-communication.html#!#parent-to-view-child)



