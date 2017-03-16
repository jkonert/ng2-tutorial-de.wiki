# Angular 2 Pipes

## Ausgangslage

Sie besitzen ein lauffähiges Angular 2 Projekt

## Ziel

Im Verlauf des Kapitels, werden Sie den Einsatz und den Gebrauch von Pipes erlernen.

Was Sie nach diesem Kapitel können werden:
* Anwenden der Standard Angular 2 Pipes
* Aufrufen von Pipes mit Parametern
* Pipes nacheinander schalten  (chaining pipes)
* Erstellen von eigenen Pipes
* Den Unterschied zwischen pure und impure Pipes
* Die Umstellung einer Pipe zu impure

---

## Inhalt

* [Einleitung](#einleitung)
* [Unterschiede zwischen Angular 1.x und Angular 2](#unterschiede-zwischen-angular-1x-und-angular-2)
* [Syntax und Aufruf Arten von Pipes](#syntax-und-aufruf-arten-von-pipes)
   * [Pipe Aufruf ohne Parameter](#pipe-aufruf-ohne-parameter)
   * [Pipe Aufruf mit Parameter(n)](#pipe-aufruf-mit-parametern)
   * [Verschachteln von Pipes](#verschachteln-von-pipes)
* [Angular 2 Pipes](#angular-2-pipes)
   * [Async Pipe](#async-pipe)
   * [Währung Pipe](#währung-pipe)
   * [Datum Pipe ](#datum-pipe)
   * [I18nPlural Pipe](#i18nplural-pipe)
   * [I18nSelect Pipe ](#i18nselect-pipe)
   * [JSON Pipe](#json-pipe)
   * [Prozent Pipe](#prozent-pipe)
   * [Slice Pipe](#slice-pipe)
   * [Großbuchstaben Pipe](#gro%C3%9Fbuchstaben-pipe)
* [Eigene Pipes](#eigene-pipes)
   * [hero-age Pipe](#hero-age-pipe)
* [Pure und Impure Pipes](#pure-und-impure-pipes)
   * [Pure Pipes](#pure-pipes)
   * [Impure Pipes](#impure-pipes)
   * [Eine Pipe zu impure umstellen](#eine-pipe-zu-impure-umstellen)
* [Zusammenfassung](#zusammenfassung)
* [Hilfreiche Links](#hilfreiche-links)

---

## Einleitung

In Angular 1.x wurden `filter` benutzt um Ausgaben im `template` zu formatieren oder modifizieren. In Angular 2 werden die `filter` als `pipes` bezeichnet.
Die von Angular 2 angebotene Pipes sind im `@angular/common` enthalten und können daher direkt im `template` benutzt werden.
Somit kann beispielsweise ein Datum ***Fri Apr 15 1988 00:00:00 GMT-0700 (Pacific Daylight Time)*** mithilfe der `date` Pipe als ***April 15, 1988*** formatiert ausgegeben werden.
Neben den [von Angular 2 angebotenen piepes](https://angular.io/docs/ts/latest/api/#!?type=pipe), können auch eigene Pipes erstellt werden.

**Beispiel:**

In diesem Beispiel wird die Pipe `lowercase` und `uppercase` benutzt um den eingegebenen Text in Groß- und Kleinbuchstaben auszugeben.

```javascript
@Component({
  selector: 'lowerupper-pipe',
  template: `<div>
    <label>Some Text: </label><input #name (keyup)="change(name.value)" type="text">
    <p>Text in lowercase: <pre>'{{value | lowercase}}'</pre>
    <p>Text in uppercase: <pre>'{{value | uppercase}}'</pre>
  </div>`
})
export class LowerUpperPipeComponent {
  value: string;
  change(value: string) { this.value = value; }
}
```

**Ausgabe:**
![Ausgabe der Pipe](https://cgmgit.beuth-hochschule.de/ng2-wf/ng2-tutorial-de/wikis/07stylespipes/01-output-lowerupper-pipe.png)
---

## Unterschiede zwischen Angular 1.x und Angular 2

Zwischen Angular 2  und Angular 1.x gibt es jedoch Unterschiede. Zum Beispiel gibt es in Angular 2 die Pipes `orderBy`, `filter` und `number` nicht mehr. Jedoch sind `percent`, `async` und `decimal` neu und ersetzen die ein oder andere Pipe von Angular 1.x.

| Pipes | Angular 1.x | Angular 2 |
| -------- | :--------: | :--------: |
| currency | ✓   | ✓   |
| date  | ✓  | ✓  |
| json | ✓ | ✓ |
| limitTo | ✓ | ✓ |
| number | ✓ |  X |
| orderBy | ✓ | X |
| filter | ✓ | X |
| async | X | ✓ |
| decimal	| X | ✓ |
| percent	| X | ✓ |

[Tabellen Quelle](https://auth0.com/blog/angular2-series-working-with-pipes/)

## Syntax und Aufruf Arten von Pipes

Eine Pipe wird in Angular 2 mit dem Zeichen `|` gekennzeichnet.
Die Nutzung von Pipes wird in den folgenden Beispielen erläutert:

---

#### Pipe Aufruf ohne Parameter

Ein Aufruf einer Pipe **ohne Parameter** erfolgt sehr einfach: Hinter dem zu modifizierenden Ausdruck wird ein `|` geschrieben, gefolgt von der gewünschten Pipe `pipename`. Jedoch gibt es auch Pipes wie `slice`, die beim Aufruf **einen Parameter benötigen** !
*  Syntax: <i>Ausdruck | Pipename </i> 


*  Aufruf im `template`:
```
{{ city | uppercase }}
```

---

#### Pipe Aufruf mit Parameter(n)

Für einen Aufruf einer Pipe mit Parametern, muss die Voraussetzung erfüllt werden, dass die Pipe Parameter zulässt. In der [Dokumentation](https://angular.io/docs/ts/latest/api/#!?type=pipe) können die verfügbaren Parameter für die jeweilige Pipe nachgelesen werden. Um einen Pipe Aufruf mit Parametern zu machen, muss hinter der Pipe ein `:` eingefügt werden gefolgt mit einem Parameter.
*  Syntax: <i>Ausdruck | Pipename : Parameter </i>


*  Aufruf im `template`:
```
{{ longDate| | date:'shortTime' }}
```

Eine Pipe kann auch den Aufruf mit **mehreren Parametern** unterstützen.
*  Syntax: <i>Ausdruck | Pipename : Parameter1 : Parameter2 </i>

*  Aufruf im `template`:
``` Javascript
{{ someString | slice :0 :4 }}
```

<hr>

#### Verschachteln von Pipes

Zusätzlich ist es auch möglich, die Ausgabe einer Pipe weiter an eine andere Pipe zu übergeben, um die Modifikationen zu kombinieren.
*  Syntax: <i>Ausdruck | Pipe1 | Pipe2 </i>


*  Aufruf im `template`:
```
{{ birthday | date:'fullDate' | uppercase }}
```

<hr>

## Angular 2 Standard Pipes

In Angular 2  gibt es bereits vordefinierte Pipes. Je nach Bedarf können sie direkt im template benutzt werden. 
Im folgenden Teil, werden die Standard Pipes von Angular 2 vorgestellt. 

#### Async Pipe

Die Async Pipe `async` abonniert ein `Promise` oder `Observable` und gibt den Wert sobald es verfügbar ist aus. Somit kann diese Pipe für asynchrone Ausgaben benutzt werden. Falls die abonnierte Komponente nicht mehr verfügbar ist, wird das Abonnement ungültig. 

*  Aufruf im `template`:

``` Javascript
{{ observable_or_promise_expression | async }}
```
 [Async Beispiel](https://angular.io/docs/ts/latest/api/common/index/AsyncPipe-pipe.html)

<hr>

#### Währung Pipe

Mithilfe der `currency` Pipe können Ausgabe von Zahlen mit einer Währung angezeigt werden. Bei der Nutzung der Pipe können auch zusätzliche Parameter mit angegeben werden.

*  Syntax: *number_expression | currency[:currencyCode[:symbolDisplay[:digitInfo]]]*
*  Aufruf im `template`:

``` Javascript
{{ 10.1234 | currency:'USD':true:'2.2'}}
```
Im oben dargestellten Beispiel wird die Zahl '10.1234' mithilfe der `currency` Pipe zu '$10.12' umformatiert.

[Weitere Beispiele](https://angular.io/docs/ts/latest/api/common/index/CurrencyPipe-pipe.html)

<hr>

#### Datum Pipe

Die `date` Pipe gibt eine formatierte Ausgabe vom `Date` Objekt. 

*  Syntax: *date_expression | date[:format]*
*  Aufruf im `template`:

``` Javascript
{{ dateObj | date:'medium' }}
```
Im oben dargestellten Beispiel wird eine verkürzte Datum Ausgabe im Format 'Jun 15, 2015, 9:43:11 PM' gemacht.

[Weitere Beispiele](https://angular.io/docs/ts/latest/api/common/index/DatePipe-pipe.html)

<hr>

#### Dezimal Pipe

Die `decimal` Pipe gibt eine formatierte Ausgabe von Dezimalzahlen an. 

*  Syntax: *number_expression | number[:digitInfo]*
*  Aufruf im `template`:

``` Javascript
{{ 1.2345 | number:'2.1-2'}}
```
Im oben dargestellten Beispiel wird die dezimale Zahl von '1.2345' in '01.23' umformatiert.

[Weitere Beispiele](https://angular.io/docs/ts/latest/api/common/index/DecimalPipe-pipe.html)

<hr>

#### I18nPlural Pipe

Mit der `i18nPlural` können Zahlenwerte genutzt werden um vordefinierte Strings je nach Wert auszugeben. Dazu wird jedoch ein `mapping` Objekt benötigt welches die Ausgaben zu den jeweiligen Werten beinhaltet.

*  Syntax: *zahl | i18nPlural:mapping*

[Beispiel](https://angular.io/docs/ts/latest/api/common/index/I18nPluralPipe-pipe.html)

<hr>

#### I18nSelect Pipe

Mit der `i18nSelectPipe` können Werte verglichen werden, um vordefinierte Strings je nach Wert auszugeben. Dazu wird jedoch ein `mapping` Objekt benötigt, welches das Ausgaben zu den jeweiligen Werten beinhaltet.

Generic selector that displays the string that matches the current value

*  Syntax: *expression | i18nSelect:mapping*

[Beispiel](https://angular.io/docs/ts/latest/api/common/index/I18nSelectPipe-pipe.html)

<hr>

#### JSON Pipe

Die JSON Pipe `json` konvertiert die Eingabe zu einem JSON string.

*  Syntax: *expression | json*
*  Aufruf im `template`:

``` Javascript
{{ object | json }}
```
[Beispiel](https://angular.io/docs/ts/latest/api/common/index/JsonPipe-pipe.html)

<hr>

#### Kleinbuchstaben Pipe

Für Ausgaben von einem String in Kleinbuchstaben kann die Pipe `lowercase` benutzt werden.

*  Syntax: *string | lowercase*
*  Aufruf im `template`:

``` Javascript
{{ "HALLO ANGULAR 2" | lowercase }}
```
Das gezeigte Beispiel formatiert 'HALLO ANGULAR 2' zu 'hallo angular 2'.

<hr>

#### Prozent Pipe

Die Pipe `percent` unterstüzt die Ausgabe von Zahlen in Prozent. Für eine bessere Formatierung kann ein zusätzlicher Parameter
`digitInfo` benutzt werden.

*  Syntax: *number_expression | percent[:digitInfo]*
*  Aufruf im `template`:

``` Javascript
{{ 0.99 | percent:'.2'}}
```
Wandelt die Zahl '0.99' in '99.00%' um.

[weitere Beispiel](https://angular.io/docs/ts/latest/api/common/index/PercentPipe-pipe.html)

<hr>

#### Slice Pipe

Mit der `slice` Pipe kann ein Bereich in eine `Liste` oder ein `String` ausgeschnitten und ausgegeben werden.

*  Syntax: *array_or_string_expression | slice:start[:end]*
*  Aufruf im `template`:

``` Javascript
{{ 'abcdefghij' | slice:-4:-2 }}
```
Schneidet den 'abcdefghij' String zu 'gh'.

[weitere Beispiel](https://angular.io/docs/ts/latest/api/common/index/SlicePipe-pipe.html)

<hr>

#### Großbuchstaben Pipe

Mit der `upercase` Pipe kann ein String in Großbuchstaben ausgegeben werden.

*  Syntax: *string | upercase*
*  Aufruf im `template`:

``` Javascript
{{ "hallo angular 2" | upercase}}
```
Das gezeigte Beispiel formatiert 'hallo angular 2' zu 'HALLO ANGULAR 2' .

<hr>

## Eigene Pipes

Falls die angebotenen Pipes von Angular 2 nicht reichen, kann auch eine eigene Pipe erstellt werden.  Für die Implementierung einer eigenen Pipe, müssen ein Paar Bedingungen erfüllt werden. Es empfiehlt sich die erstellten Pipes in einen eigenen Ordner zu sammeln (wie z.B. utils ). 


**Ein simples Bespiel**

Im folgenden Beispiel ist eine eigene Pipe dargestellt, die beim Aufruf im `template` als Input einen `string` und optional auch ein Parameter vom Typ `number` bekommt. Die erstellte Pipe macht nichts besonderes. Außer eine `0` zurückzugeben. Dieses Bespiel kann als Grundgerüst für die Erstellung einer eigenen Pipe genutzt werden.

```typescript

import { Pipe, PipeTransform } from '@angular/core';

/*
 * Empty pipe
 */
@Pipe({
    name: 'pipename',
    pure: true
})
export class EmptyPipe implements PipeTransform {

    transform(inputValue: string, optionalParameter: number): any {

        // Do something

        // return something
        return 0;
    }
}

```

Nötige Schritte zur Erstellung einer eigenen Pipe


1.  Eine leere Typescript Datei (z.B empty.pipe.ts) für die eigene Pipe
2.  Import von `Pipe`, `PipeTransform`
3.  Einfügen von `@Pipe`
4.  Pipe-Namen, welches beim Aufruf benutzt wird, bei `name` festlegen 
5.  pure Paramter setzen (siehe pure impure pipes)
![Eigene Pipe definieren](https://cgmgit.beuth-hochschule.de/ng2-wf/ng2-tutorial-de/wikis/07stylespipes/02-own-pipe-annotated-code.png)

6.   Erstellung einer Klasse (hier `EmptyPipe`) und die Implementierung von `PipeTransform`
7.   Nutzung der transform Methode um Pipe Funktionalität zu definieren
8.   Pipe input, output und zustätzliche Pipe Parameter festlegen
9.   Einen return Wert am Ende zurückgeben
10. Klasse mit `export `nach außen verfügbar machen
![Eigene Pipe definieren 2](https://cgmgit.beuth-hochschule.de/ng2-wf/ng2-tutorial-de/wikis/07stylespipes/03-own-pipe-annotated-code.png)

11. Die erstellte Pipe in ein Modul importieren
12. Pipe in die `declarations` einfügen
![Eigene Pipe nutzen](https://cgmgit.beuth-hochschule.de/ng2-wf/ng2-tutorial-de/wikis/07stylespipes/04-pipe-import-usage.png)

#### hero-age Pipe

Im folgenden Beispiel wird eine eigene Pipe erstellt, die als Input ein `date string` entgegen nimmt und die Differenz in Jahren als ein `string` ausgibt. Damit könnte das Alter einer Person (in diesem Fall von einem Hero ) berechnet und ausgegeben werden. Zusätzlich kann durch den `number` Parameter `minAge` eine Altersgrenze festgelegt werden, um eine Alterskontrolle durchzuführen. Zum Code [07_Styles_Pipes](https://cgmgit.beuth-hochschule.de/ng2-wf/ng2-tutorial-de/tags/07_Styles_Pipes).

**hero-age.pipe.ts**
```javascript
/**
 * Created by Samed Sulanc on 12.12.2016.
 * Email: Samed.sulanc@yahoo.de
 */
import { Pipe, PipeTransform } from '@angular/core';

/*
 * Shows the age of an Hero
 * Takes a birthday date and calculates the age. Optionally minAge parameter can used 
 * which compares the age with the minAge and returns a string which contains "hero too young!" with the age.
 * This happens if the age is under the minAge limit. 
 * If the pipe is used without parameter the result will be just the age as String
 * Usage:
 *   date | showAge[:minAge]
 * Example:
 *   {{ birthdayDate |  showAge:18}}
 *
 */
@Pipe({name: 'showAge'})
export class HeroAgePipe implements PipeTransform {

    transform(bday: string, minAge: number): any {

        let today = new Date();
        let bdayDate = Date.parse(bday);

        let age = Math.floor((today.getTime() - bdayDate) / 1000 / 60 / 60 / 24 / 365);

        if(!!minAge)
        {
            if(minAge < age)
                return age;
            else
                return age+" hero too young!"
        }
        return age;
    }
}
```
<hr>

## Pure und Impure Pipes

Es gibt zwei verschiedene Arten von Piepes **pure** und **impure**. Alle Pipes sind standardmäßig **pure**. Nur bei Bedarf können Pipes auf **impure** umgestellt werden.

#### Pure Pipes

Pure Pipes werden aufgerufen wenn sich ein primitiver Typ (String, Number, Boolean, Symbol) oder eine Objekt-Referenz ändert. 
Angular merkt nicht wenn die Referenz auf ein Objekt gleich bleibt aber sich der Inhalt ändert (zb. bei Array, Object, Date, Function). Um die Ausgabe der Pipe bei solchen Änderungen zu aktualisieren werden impure Pipes benutzt.
 
#### Impure Pipes

Impure Pipes sind für das Arbeiten mit Arrays und Objekten gut geeignet.
Jedoch ist eine impure pipe nicht sehr empfehlenswert, da die `transform()`-Methode bei jedem component change detection cycle  (also bei jedem Javascript Event) ausgeführt wird und somit auch viel Leistung kostet. Es wird daher Empfohlen nur einfache Operationen in einer impure Pipe zu benutzen. 

#### Eine Pipe zu impure umstellen

Die Umstellung der Pipe zu `impure` wird in '@Pipe' vorgenommen. 
Dazu wird der `boolean` Wert von `pure` in `false` umgestellt.

``` Javascript
@Pipe({
  name: 'myPipe',
  pure: false
})
```
<hr>

## Zusammenfassung

In diesem Kapitel haben Sie gelernt, wie eine Pipe mittels `|` aufgerufen und ebenfalls auch damit verschachtelt werden können. Sie haben gesehen wie Pipes mit Parametern mithilfe von `:` aufgerufen werden. Falls eine der **Standard Pipes** von Angular 2 den Bedürfnissen nicht genügen sollte, können Sie nun auch eigenen Pipes erstellen. Ebenfalls wissen Sie nun welche Pipes von Angular 1.x nicht mehr in Angular 2 vorhanden sind. Sie haben ebenfalls die Unterschiede zwischen einer pure und impure Pipe kennengelernt. Der Einsatz einer impure Pipe ist nur in besonderen Fällen nötig (Beispielsweise möchten Sie bei jeder Content-Änderung des Arrays oder Objektes, die Ausgabe aktualisieren) zudem kann es bei falschem Gebrauch, schnell zu Geschwindigkeitsverlusten kommen. 

---

## Hilfreiche Links

Hier ein kleiner [Cheat Sheet](https://www.cheatography.com/nathane2005/cheat-sheets/angular2-pipes/).
