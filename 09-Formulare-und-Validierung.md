# Formulare und Validierung

## Einleitung
Wir wollen schauen, wie wir ohne größeren Aufwand eine Validierung inklusive Fehlermeldungen in ein Formular einbauen können.  
Interessant wird auch zu sehen, wie leicht es ist einen eignen Validierer zu schreiben und zu verwenden. Aber dazu später.

## Ziel
Ziel dieses Kapitels ist es dir mit folgenden Themen nahezubringen:
1. [Form-Elemente mittels ngModel Direktive für die Validierung anreichern](#1)
2. [Fehlermeldungen mittels Template Reference Variablen und CSS-Klassen ein- und ausblenden](#2)
3. [ngForm und ngSubmit verwenden](#3)
4. [Eigene Validierer (Validators) schreiben können](#4)

<a name="1"></a>
## Form-Elemente mittels ngModel Direktive für die Validierung anreichern

Die ngModel Direktive kennen wir bisher für das [Two-Way Binding](https://raw.githubusercontent.com/wiki/jkonert/ng2-tutorial-de/02-Binding/edit#two-way-data-binding).
<br /> Wir können es aber auch für die Validierung eines Formulars verwenden.
<br /> Wir zeigen nun Schritt für Schritt, was du in deinem Code anpassen musst. Beispielsweise hast du folgenden Code:

```html
<div>
        <label> Name: </label> <input placeholder="name"/>
</div>
```
Der erste Schritt ist nun, dieses Div in einem Form-Tag zu kapseln:
```html
<form>
    <div>
        <label> Name: </label> <input placeholder="name"/>
   </div>
</form>
```
Nun werden wir im zweiten Schritt den Wert des Inputfeldes mit einem Model binden:
```html
<form>
    <div>
        <label> Name: </label> <input [(ngModel)]="hero.name" placeholder="name"/>
   </div>
</form>
```
So weit so gut. Das kennen wir ja schon!
<br /><br /> Wir vergeben nun dem Inputfeld eine ID, einen Namen und weisen das Label dem Inputfeld zu:
```html
<form>
    <div>
        <label for="name"> Name: </label>
        <input [(ngModel)]="hero.name" placeholder="name"
        id="name"
        name="name"
        />
   </div>
</form>
```
<br />Soll dieses Feld zwingend auszufüllen sein, schreiben wir einfach ein "require" dazu:
```html
<form>
    <div>
        <label for="name"> Name: </label>
        <input [(ngModel)]="hero.name" placeholder="name"
        id="name"
        name="name"
        require
        />
   </div>
</form>
```
Toll! Aber was bringt uns das nun?

### ngModel bringt uns mehr, als einfach nur Two-Way Binding

Wenn wir ngModel in einem Formular verwenden, haben wir die Möglichkeit zu erfahren,
<br /> ob ein Inputfeld von einem User berührt worden ist, ob der Wert geändert worden ist und ob der Wert valide ist.
<br /><br /> Dafür vergibt ngModel automatisch bestimmte CSS Klassen:
<br /><br /> 1. Ein Inputfeld wurde noch nicht besucht: **ng-untouched**
<br /> 2. Ein Inputfeld wurde besucht: **ng-touched**
<br /><br /> 3. Der Wert eines Inputfeldes wurde nicht geändert: **ng-pristine**
<br /> 4. Der Wert eines Inputfeldes wurde geändert: **ng-dirty**
<br /><br /> 5. Der Wert eines Inputfeldes ist valide: **ng-valid**
<br />6. Der Wert eines Inputfeldes ist nicht valide: **ng-invalid**

<a name="2"></a>
## Fehlermeldungen mittels Template Reference Variablen (#name="ngModel") <br />und CSS-Klassen ein- und ausblenden

Um die CSS Klassen nutzen zu können, werden wir eine Template Referenz Variable einbauen<br />und einen Div anlegen der nur gerendert wird, 
wenn der Wert des Inputs geändert und dadurch invalide geworden ist.

```html
<form>
     <div>
        <label for="name"> Name: </label>
        <input [(ngModel)]="hero.name" placeholder="name"
        id="name"
        name="name"
        require
        #name="ngModel"
        />
    </div>
    <div [hidden]="name.valid || name.pristine">
        Name is required
    </div>
</form>
```
<br />Wir haben also den Wert vom Inputfeld "name" mit dem hidden-Wert des nachfolgenden Div gebunden.

<a name="3"></a>
## ngForm und ngSubmit verwenden

Mittels **ngForm** können wir das gesamte Formular mit allen Inputfeldern und dessen Werte (auch dessen Validität) in einer Variablen speichern.
<br />Diese können wir zum einen dafür verwenden einen Submit erst zuzulassen, wenn alle Werte valide sind
<br />und zum anderen können wir die Variable mit sgSubmit an eine eigene Funktion weiterzugeben,
<br />um dort mit dessen Werten weiterzuarbeiten oder diese weiterzuleiten.
<br />Wie bauen wir das nun in unser Formular ein?
<br /><br />Zu allererst legen wir den Submitbutton an, der nur aktiviert ist, wenn alle Werte des Formulars valide sind.
```html
    <button type="submit" [disabled]="!myForm.form.valid">Submit</button>
```
<br />Wir haben **myForm** bisher noch nicht angelegt. Das wollen wir nun im folgenden tun.
<br />Zudem bauen wir **ngSubmit** ein und sehen, wie leicht dies zu verwenden ist.

```html
<form (ngSubmit)="onSubmit(myForm)" #myForm="ngForm">
     <div>
        <label for="name"> Name: </label>
        <input [(ngModel)]="hero.name" placeholder="name"
        id="name"
        name="name"
        require
        #name="ngModel"
        />
    </div>
    <div [hidden]="name.valid || name.pristine">
        Name is required
    </div>
    <button type="submit" [disabled]="!myForm.form.valid">Submit</button>
</form>
```
<br />Die Methode **onSubmit** müssen wir natürlich selbst implementieren. Ein Beispiel könnte wie folgt aussehen:
```typescript
onSubmit(myForm: NgForm) {
    console.log(myForm.value); // { name : 'Testname' }
    console.log(myForm.valid);  // true
}
```

<a name="4"></a>
## Eigene Validierer (Validators) schreiben können

### Was ist ein Validator?

Ein Validator ist eine Funktion, die ein FormControl oder mehrere Steuerelementen auf zulässigkeit prüft und eine Sammlung von Fehlern zurückgibt. Wird eine Null-Map zurückgegeben bedeutet dies das die Validierung bestanden wurde.

Die Klasse Validators stellt einige Validatoren zur Verfügung, die von Formularsteuerelementen verwendet werden. Zu diesen Validatoren gehören:
* required
* requiredTrue
* minLength
* maxLength
* pattern
* nullValidator
* compose
* composeAsync

### Eigenen Validierer (eigene Direktive) schreiben

Da die Standard Validierer manchmal nicht ausreichen oder zur Anforderung passen, kann man sich seinen eigenen Validierer schreiben.
<br><br>
Der Validierer im folgenden Beispiel nutzt ein Pattern, welches überprüfen soll das keine Nummern verwendet wurden.
<br><br>
In einer eigenen Typescript Datei (hier name-validator.ts):
1. Import von  Directive, Validator, NG_VALIDATORS, FormControl
2. @Directive einfügen
3. Den Namen des Selektors hinzufügen mit selector
4. providers hinzufügen
5. Die Validator Klasse erstellen (hier NameValidator) und Validator implementieren
6. Die Vatiable validator als Function setzen
7. Im constructor validator die Validieriunngsfunktion zuweisen (hier validateName)
8. Die validate Methode mit dem input FormControl hinzufügen, um validieren zu können
9. Funktion für den eigentlichen Validierer schreiben (hier validateName)
10. Zurückgeben, ob der Validierer bestanden wurde

```typescript
import { Directive } from '@angular/core';
import { Validator, NG_VALIDATORS, FormControl } from '@angular/forms';

function validateName(c : FormControl){
    let NO_NUMBER = /^([^0-9])*$/i;
    return NO_NUMBER.test(c.value) ? null :{
        validateName: {
            valid: false
        }
    }
}
@Directive({
    selector: '[validateName][ngModel]',
    providers: [
        { provide: NG_VALIDATORS, useExisting: NameValidator, multi: true }
    ]
})
export class NameValidator implements Validator {
    validator: Function;
    constructor(){
        this.validator = validateName;
    }
    validate(c : FormControl){
        return this.validator(c);
    }
}
```

In der app.modules.ts Datei:
1. FormsModule importieren
2. Validator importieren (hier NameValidator)
3. Validator in declarations einfügen

```typescript
import {NgModule}      from '@angular/core';
import {BrowserModule} from '@angular/platform-browser';
import {FormsModule}   from '@angular/forms';
import {AppComponent}  from './app.component';
import {NameValidator} from './name-validator';

@NgModule({
  imports: [
    BrowserModule,
    FormsModule
  ],
  declarations: [
    AppComponent,
    NameValidator
  ],
  bootstrap: [AppComponent]
})
export class AppModule {
}
```

### Validierer einbinden

In der Componente:
1. Importieren von  Validator, NameValidator, FormGroup, FormControl
2. Die Inputfelder in einem FormGroup einem FormControl zuweisen und die jeweiligen Validatoren hinzufügen

```typescript
import { Validator, FormGroup, FormControl } from "@angular/forms";
import { NameValidator } from './name-validator';
```
[…]
```typescript
this.form = new FormGroup({
  name: new FormControl('',[
      Validator.required,
	NameValidator.validateName
  ])
})
```

Im HTML:
1. Den Namen des Selektors (hier validateName) für den Validierer im Input nutzen

```html
<form #form="ngForm">
  <div class="form-group">
    <label for="name">Name</label>
    <input type="text" class="form-control" id="name"
           required
           validateName
           [(ngModel)]="model.name" name="name" #name="ngModel" ngControl="#name">
  </div>
</form>
```


## Quellen:
* https://blog.thoughtram.io/angular/2016/03/14/custom-validators-in-angular-2.html
* https://angular.io/docs/ts/latest/api/forms/index/Validators-class.html
* https://angular.io/docs/ts/latest/api/forms/index/Validator-interface.html