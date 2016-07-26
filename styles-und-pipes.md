# 07 Styles und Pipes

## Inhalt:
- [Styles Einbinden](#styles-einbinden)
- [Was sind Pipes](#was-sind-pipes)
- [Pipes benutzen](#pipes-benutzen)
- [Pipes erweitern](#pipes-erweitern)
- [Weitere Standard Pipes](#weitere-standard-pipes)
- [Pure und Impure Pipes](#pure-und-impure-pipes)
- [Weiterführende Links](#weiterführende-links)

## Styles Einbinden
Styles werden in Angular 2 im @Component angegeben unter styleUrls:

**Boolean**
```javascript
@Component({
styleUrls: ['/style.css', '/css/style2.css']
)}
```
Die Style eigenschaften werden dann in allen Untercomponents benutzt. Sobald aber ein Untercomponent einen eigenen Style benutzt und dort gleiche Sachen beschrieben werden, werden die vom Untercomponent Style genommen. Die Styles werden in der CSS Datei dann in der ganz normalen Syntax geschrieben.


## Was sind Pipes
Pipes sind eine einfache Transformationen von Werten, die es vereinfachen sollen verschiedenste Werte darzustellen. Es gibt verschiedene Standard Pipes wie DatePipe(womit man das Datum formatieren kann), UpperCasePipe und LowerCasePipe(welche die Lettern groß oder klein formatieren), CurrencyPipe(Währungsangabe), PercentPipe(Prozentangabe) etc.. Des weiteren kann Pipe auch selber erstellen und einbinden.

## Pipes benutzen
**Einfache Pipe Benutzung**
```javascript
<h2>
      {{selectedHero.name | uppercase}} is my hero
</h2>
```

**Erweiterte Pipe Benutzung**

```javascript
<p>
      The Birthday is {{birthday | date:format | uppercase}} 
</p>

export class Birthday{
   private birthday = new Date();
   toggle = true;

   get format() { return this.toggle ? 'shortDate' : 'fullDate'}
   toggleFormat() { this.toggle = !this.toggle; }

}
```
Wie man hier sehen kann, kann man 2 Pipes auch gleichzeitig anwenden in dem man sie einfach hinter einander schreibt.


## Pipes erweitern
Man kann auch eigene Pipes erstellen die man sich dann importieren lassen kann um sie dann zu benutzen. Dazu erstellt man erstmal eine Pipe wie hier:

**Eigene Exponential Pipe**

```javascript
@Pipe({name: 'exponential'})
export class Exponential imlements PipeTransform {
   transform(value: number, exponent: string): number {
      let exp = parseFloat(exponent);
      return Math.pow(value, isNaN(exp) ? 1 : exp);
   }
}
```
Wie man hier sieht wird die PipeTransform implementiert, die man auch importieren muss sowie die Pipe an sich.

```javascript
import { Pipe, PipeTransform } from '@angular/core';
```

Nachdem man die Pipe erstellt hat muss man nur noch in seinem Component drauf zu greifen. Dazu muss die erstellte Pipe importiert werden.

```javascript
import { Exponential } from './exponential.pipe.ts';
```
Desweiteren muss sie im @Component unter den Pipes angegeben werden.

```javascript
@Component ({
     tamplate: `<p> Exponential: {{exponent | exponential: factor }} </p>

)}

export cllass ExponentialCalculator {
   exponent = 5;
   factor = 1;
}
```

## Weitere Standard Pipes

**CurrencyPipe**
```javascript
<p> the price is {{ 20 | currency: 'EUR' }}
```

**SlicePipe**
```javascript
<p> the price is {{ 20 | currency: 'EUR' }} of the {{ beispiel.name | slice:0:2}} // stellt nur die ersten 2 Buchstaben vom Namen dar
```

## Pure und Impure Pipes
Die ganzen Standard Pipes sind pure Pipes.  Pure Pipes ändern einen Primitiven Imput Wert (String, Number, boolean etc.) oder eine Object Referenz(Date, Array, Function, Object)

Mit Impure Pipes kann man Transformationen von nicht gleichen Werten(Datentypen) durchführen. Man sollte jedoch möglichts einfache/schnelle Transformationen verwenden, da zu aufwendige Transformationen instabil werden könnten. Für die Benutzung muss man die Pipe pure auf false stellen(sonst automatisch auf true).
```javascript
@Pipe({
   name: 'beispielPipe'
   pure: false
})
```

## weiterführende Links

https://angular.io/docs/ts/latest/guide/pipes.html

https://medium.com/front-end-hacking/angular-2-let-s-talk-about-pipes-ng-filter-in-angular-1-f46319edaf73#.gwbk3z7e6

http://briantroncone.com/?p=623




***Autor : Jörg Kandziora***