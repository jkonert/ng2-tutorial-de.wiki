# 10 Erweiterungen für Angular 2
**Achtung: Dieser Tutorial-Teil basiert noch auf der RC4 von AngularJS2**. 
Der Quellcode im Repository ist bereits 100% aktualisiert und lauffähig mit AngularJS v2.1.1 .

## Inhalt:
* [Attribut Direktive](#attribut-direktive)
* [Content Projektion mit ng-content](#content-projektion-mit-ng-content)
* [Querys](#queries)


## Attribut Direktive:
Anders als Components fügen Attribut Direktive einem DOM-Element neue Funktionalität hinzu. Im Beispiel schreiben wir ein Directive was jedem Element ein Popup hinzufügen kann. 
```html
<span popup title="{{hero.name}}">
       {{hero.id}}
</span>
``` 
Unser Decorator für das Direktive sähe so aus: 

```javascript
@Directive({
    selector: '[popup]',
    inputs: ['title'],
    exportAs: 'popup',
})
```
Der Selektor sucht nun auf allen Elementen nach dem entsprechenden Attribut und wendet die Funktionalität unseres Directives an. Als input haben wir das title Attribut. Wir können hier ebenfalls die @Input Notation benutzen. 
ExportAs stellt unser Directive anderen Elementen im gleichen Scope zur Verfügung.  Dies sähe folgendermaßen aus: 

```html
<!--Show exportAs-->
<div popup title="Hello" #p1="popup">
</div>
<button (click)="p1.displayPopover()">
        Trigger Popover
</button>
```
Wir haben unser Directive mit der Referenz "p1" exportiert und können nun von einem fremdem Element innerhalb des des gleichen Components auf Funktionen des Directives zugreifen (displayPopover())

Schauen wir uns Beispiel-Code für das komplette Directive an: 

```javascript
import { Directive, ElementRef, Input, HostListener, Renderer } from '@angular/core';
import { QueryList, Query } from '@angular/core';
import { PopoverComponent } from '../components/popover/popover'

@Directive({
    selector: '[popup]',
    inputs: ['title'],
    exportAs: 'popup',
    host: {
        // '(click)' : 'displayPopover()',
        // '(mouseenter)' : 'displayPopover()',
        // '(mouseleave)' : 'hidePopover()'
    }
})

export class Popup {
    //title: string;
    popovers: QueryList<PopoverComponent>;
    popover: PopoverComponent;

    @Input('title') title: string;

    @HostListener('mouseenter') onMouseEnter() {
        this.displayPopover();
    }

    @HostListener('mouseleave') onMouseLeave() {
        this.hidePopover();
    }

    constructor(el: ElementRef, renderer: Renderer) {
        renderer.setElementClass(el.nativeElement, "qs", true);
    }

    ngAfterContentInit() {
        this.popover = this.popovers.toArray()[0];
        this.popover.title = this.title;
    }

    displayPopover(): void {
        this.popover.active = true;
    }

    hidePopover(): void {
        this.popover.active = false;
    }
}
```

Die @HostListener warten hier darauf, dass die entsprechenden Events auf dem Hostelement gefeuert werden. Das gleiche ist auch mit dem host-Objekt im Decorator möglich. 
Mittels dem ElementRef Objekt haben wir außerdem eine Referenz auf das Hostelement und können so zB wie hier im Konstruktor die CSS Klasse verändern. 


# Content Projektion mit ng-content
Wer noch aus Angular1 das transclusion Konzept kennt, findet es in Angular2 als ng-content wieder. Es geht darum das inner-HTML eines Components normalerweise durch sein Template ersetzt wird. 
Haben wir zum Beispiel ein Tabset Component mit verschiednen Tabs, etwa so: 

```html
<Tabset>
   <Tab></Tab>
   <Tab></Tab>
</Tabset>
```
würden normalerweise alles zwischen dem öffnenden und schließenden Tag überschrieben werden von folgendem Template-Code:
```javascript
@Component({
    selector: 'tabset',
    template: `
                <!--tab header-->
                <div class="ui top attached tabular menu">
                    <a *ngFor="let tab of tabs" [class.active]="tab.active" (click)="setActive(tab)">
                        {{ tab.title }}
                    </a> 
                </div>
                <hr>     `
 })
```

Dies soll aber nur der immer gleicher Header des Tabsets darstellen. Wir brauchen also eine Möglichkeit diesen statischen Content mit dynamischen Content zu verbinden. Wie schaffen wir es also die einzelnen Tabs an das Template des Components anzufügen? Genau so: 

```javascript
@Component({
    selector: 'tabset',
    template: `
                <!--tab header-->
                <div class="ui top attached tabular menu">
                    <a *ngFor="let tab of tabs" [class.active]="tab.active" (click)="setActive(tab)">
                        {{ tab.title }}
                    </a> 
                </div>
                <hr>
                <!--tabs-->
                <section>
                    <ng-content></ng-content>
                </section> `          
 })
```

Den Content den Angular zwischen den Tags des Tabset Components im template findet projeziert es zwischen die ```<ng-content></ng-content>``` Tags. 

# Queries
Um auf Child-Elemente eines Components zugreifen zu können verwenden wir Queries. In den obrigen Tabset Beispiel brauchen wir zum beispiel eine Referenz auf all unsere Tab-Childs damit wir entscheiden können welcher Tab aktiv sein soll. Dazu importieren wir Query und QueryList und als Beispiel den Tab Child Component.
```
import { Component, AfterContentInit, QueryList, Query } from "@angular/core";
import { Tab } from "../tab/tab";
```

Als Code fügen wir dann im Tabset Component folgendes hinzu: 

```javascript
export class Tabset {

    tabs: QueryList<Tab>;

    constructor(@Query(Tab) tabs:QueryList<Tab>) {
        // query childeren
        this.tabs = tabs;
    }

    ngAfterContentInit() {
        // init tabs
        this.tabs.toArray()[0].active = true;
    }

    setActive(tab: Tab) {
        // set clicked tab as active
        this.tabs.toArray().forEach((t) => t.active = false);
        tab.active = true;
    }
}
```

Wir haben jetzt mit ```this.tabs``` eine Referenz auf die alle Tab-Children. <b>Wichtig: </b> auf diese Referenz sollte erst im LifeCycle Hook AfterContentInit zugegriffen werden, da vorher nicht garantiert werden kann, dass auch wirkluche alle Childs bereits initialisiert wurden. In unserem weil setzen wir aus der Liste das erste Element auf active.

<b>Achtung: Queries gelten in der aktuellen Ng2 Version als depricated!</b> 