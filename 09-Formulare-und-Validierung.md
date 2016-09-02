# 09 Formulare und Validierung
Folgende Dokumentation ist in Bezug auf die Tour-of-Heroes Applikation auf dem Stand des Commits : 0ce028f5a975de7e81958102f9bc6b82f1a64838
## Inhalt 
*__ACHTUNG:__* in Teilen __VERALTET__ seit: 12.07.2016 

__[Hier](https://angular.io/docs/ts/latest/guide/forms.html)__ geht es zur aktuellen Formular-Dokumentation auf englisch
- [Allgemeines] (#allgemeines)
- [Controls](#controls)
- [ControlGroups](#controlgroups)
- [Formbuilder](#formbuilder)
- [Validators](#validators)
- [Neue Formular API](#neue-formular-api)

## Allgemeines

Formulare lassen sich einfach über das HTML-tag ``` <form></form>``` erzeugen.
```<input/>``` Elemente werden automatisch von Angular2 mit CSS-Klassen 
 versehen, abhängig ist dies vom Zustand des jeweiligen Input-Feldes: 

| Klasse        | Bedeutung    |
| :-------------: |------------------|
|.ng-touched| Das Input-Feld wurde bereits besucht      |  
| .ng-untouched | Das Input-Feld wurde noch nicht besucht     |
| .ng-pristine  | Der Wert des Input-Feldes ist noch unverändert| 
|.ng-dirty| Der Wert des Input-Feldes wurde verändert | 
|.ng-valid | Der eingegebene Wert ist ein valider Wert      |  
| .ng-invalid | Der eingegebene Wert ist unzulässig      |
---
## Controls
Controls bilden die kleinste Einheit innerhalb eines Formulares. Ein Control steuert genau ein Attribut eines Models bzw. ein Input-Feld. Controls beinhalten u.a. die Möglichkeit der Abfrage der Validität ```<button type="submit" [disabled]="!control.valid">Save</button>```
## ControlGroups
Mehrere Controls lassen sich zu ControlGroups kombinieren. ControlGroups lassen sich ebenso Schachteln, um so komplexe, sinnvoll gruppierte Control-Einheiten zu erzeugen.  Genau wie Controls besitzen ControlGroups auch die Abfrage der Validität einer Eingabe. Diese Bezieht sich dann auf die Validität aller Controls, welche in der ControlGroup vorhanden sind. ```<button type="submit" [disabled]="!controlGroup.valid">Save</button>```
```
import {ControlGroup} from "@angular/common";

export class HeroFormBuilderComponent implements OnInit {
    @Input() hero: Hero;
    controlGroup : ControlGroup;
	...
}
```
## FormBuilder
Mit Hilfe des FormBuilders lassen sich nun die Controls gruppieren und mit Möglichkeiten der Validierung versetzen.
```
import {FormBuilder,Validators} from "@angular/common";
...

constructor (private heroService: HeroService, private formBuilder: FormBuilder) {
 }

initControlGroup(hero : Hero) :ControlGroup {
    return  this.formBuilder.group({
        id : [hero.id],
        name: [
            Hero.getName(hero),
            //Es können beliebig viele Validatoren kombiniert werden
            Validators.compose([
                Validators.maxLength(8),
                Validators.minLength(3),
                Validators.required,
                //Hier wird ein eigener Validator verwendet
                HeroNameValidator.startsWithNumber
            ]) ],
        age : [Hero.getAge(hero),Validators.required],
        placeOfResidence : [Hero.getPlaceOfResidence(hero),Validators.pattern('[A-Za-z0-9]{5}')],
        favoriteWeapon:[Hero.getFavoriteWeapon(hero),Validators.required]
    })
}
...
```
Unter Verwendung der ngSubmit Direktive stellen wir sicher, dass beim Klicken auf den Speicher-Knopf auch unsere Speicher-Funktion aufgerufen wird.
```
<form *ngIf="hero" (ngSubmit)="save()" [ngFormModel]="controlGroup" >
``` 
Desweiteren weisen wir hier dem ngFormModel unsere ControlGroup zu.
```
<input 
    type="text"     
    name="name"          
    [ngFormControl]="controlGroup.controls['name']"             
    #name="ngForm">
```
Das Binding erfolgt über ngFormControl. Ebenso ist es natürlich dennoch möglich das 2-way-Databinding unter Verwendung von ```[(ngModel)]="hero.name"``` zu verwenden



## Validators
 Wie bereits im [Formbuilder](#formbuilder) Beispiel zu sehen, ist es Möglich die Controls mit unterschiedlichen Validatoren auszustatten.
Im Codebeispiel verwenden wir vor allem bereitgestellte Arten der Validierung der ```Validators```-Klasse aus```@angular/common```.
Darüber hinaus gibt es die Möglichkeit eigene Validatoren zu schreiben. 
```
import {Control} from "@angular/common";

interface ValidationResult {
    [key:string]:boolean;
}
export default class HeroNameValidator {

    static startsWithNumber(control:Control):ValidationResult {
        if (control.value !="" && !isNaN(control.value.charAt(0)))
        {
            return { "startsWithNumber": true }
        }
        return null;
    }
}
```
In diesem Codebeispiel wird für den Fall, dass der Wert des zu validierenden Controls mit einer Zahl beginnt, das Objekt ```{ "startsWithNumber": true }``` zurückgeliefert.
***
## Neue Formular API
Seit dem 12.07.2016 wird von Angular2 offenbar eine Neue Formular-API verwendet.
Dies benötigt eine Änderung der ```main.ts``` und das Deaktivieren des alten und Hinzufügen der neuen Providers. Inwiefern sich diese Änderung auf bereits bestehende Anwendungen auswirkt, kann zu diesem Zeitpunkt nicht beantwortet werden und bleibt abzuwarten.
```
import { bootstrap }    from '@angular/platform-browser-dynamic';
import { disableDeprecatedForms, provideForms } from '@angular/forms';
import { AppComponent } from './app.component';
bootstrap(AppComponent, [
  disableDeprecatedForms(),
  provideForms()
 ])
 .catch((err: any) => console.error(err));
```