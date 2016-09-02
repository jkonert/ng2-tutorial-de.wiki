# 05 Services und Data Providers

## Ziele
- eigene Services schreiben, die Daten anbieten
- verstehen was Dependency Injection ist und was es damit zu tun hat
- Nutzung von Providers
- lernen wie asynchrone Services umgesetzt werden können

## Inhalt:
- [Dependency Injection](#dependency-injection)
- [Services und Data Providers](#services-und-data-providers)
- [Angular Injectoren](#angular-injectoren-der-injector-baum)
- [Fazit](#fazit)

# Dependency Injection #

Um zu verstehen wie Services und Data Providers funktionieren müssen wir zunächst klären was Dependency Injection ist, wie diese im allgemeinen Funktioniert und wie Sie in Angular funktioniert. 

## Was ist DI eigentlich? 

DI ist ein wichtiges Anwendungs Design Muster und angular bringt sein eigenes DI framework mit sich. Es ist praktisch unmöglich eine angular app ohne DI zu entwickeln .
DI bedeutet eigentlich nichts anderes, als Abhängigkeiten zu konkreten Implementierungen aufzulösen indem man mit Interfaces, Constructor Injection oder Setter Injection arbeitet. Das sorgt dafür, dass die aufrufende Komponente oder Klasse die Abhängigkeiten an die aufgerufene Komponente oder Klasse zur Laufzeit übergibt und Abhängigkeiten somit  nicht statisch z.B. im Constructor erzeugt werden.

## Wozu überhaut DI?

In einem herkömmlichen objekt orientierten Programm  ist jedes Objekt selbst dafür zuständig , seine Abhängigkeiten, also andere benötigte Objekte und Resourccen, zu verwalten. Dafür muss jeden Objekt Kenntnisse seiner Umgebung haben, die es zur Erfüllung seiner Aufgabe eigentlich garnicht benötigen würde. 
Mit DI ist es möglich die Verantwortlichkeit für den Aufbau des Abhängigkeitsnetzes zwischen Objekten eines Programmes aus den einzelnen Klassen in eine zentrale Komponenten zu überführen. Somit ist es möglich Software entsprechend des [Single-Responsibility-Prinzips](https://de.wikipedia.org/wiki/Single-Responsibility-Prinzip) zu entwerfen.

Konkreter erleichtert DI vor allem die Entkopplung der Systemkomponenten und sind die Komponenten in einem Software System loser gekoppelt führt das zu einer verbesserten Testbarkeit. Weitere Vorteile sind u.a. die Steigerung der Code Lesbarkeit bzw. Verständlichkeit und eine gesteigerte Qualität durch die Verringerung der Komplexität.

Ein sehr zu empfehlendes abstraktes Beispiel der DI ist [Die Metapher mit dem Meister und dem Lehrling](https://blogs.msdn.microsoft.com/dmx/2014/10/14/was-ist-eigentlich-dependency-injection-di/) von [Daniel Meixner](https://social.msdn.microsoft.com/profile/DanielMeixner) 

## Vorteile von DI erklärt in TypeScript

Lasst uns mit dem folgenden Code anfangen: 

```typescript
export class Car {
  public engine: Engine;
  public tires: Tires;
  public description = 'No DI';
  constructor() {
    this.engine = new Engine();
    this.tires = new Tires();
  }
  // Method using the engine and tires
  drive() {
    return `${this.description} car with ` +
      `${this.engine.cylinders} cylinders and ${this.tires.make} tires.`
  }
}
```

Unsere Klasse `Car` erzeugt alles was es braucht in in seinem Constructor, also wo liegt eigentlich das Problem dabei? 

Das Problem ist das unser `Car` nicht flexibel, gekoppelt und schwer testbar ist. 

`Car` braucht eine Engine und Tires aber anstatt nach Ihnen zu fragen erstellt es seine eigenen 2 Kopien von diesen zwei sehr spezifischen Klassen `Engine` und `Tires`. 

Abwer wo liegt den nun das Problem? 

Was passiert wenn die `Engine` Klasse weiterentwickelt wird und der Constructor neue Parameter benötigt?  Unser Klasse funktioniert nicht mehr und wird es auch nie wieder sofern wie Sie nicht ändern und den code mit etwas wie z.B.  `this.engine = new Engine(theNewParameter)` anpassen. 
Eigentlich sollte es für die Implementierung der  Klasse `Car` völlig egal sein was für Constructor-Parameter die Klasse `Engine` hat aber durch den Code den wir oben geschrieben haben, erzeugen wir diese enge, unerwünschte Kopplung der beiden Klassen.

Und was passiert wenn wir die Marke unserer Reifen ändern wollen? Schade, wir sind an die `Tires` Implementierung gebunden und müssen die Marke nehmen die `Tires` erstellt.  Jetzt sagt ihr vielleicht, kein Problem dann ändern wir die Implementierung der Klasse `Tires`. Aber moment wird Tires vielleicht noch von LKW's, Bussen oder Flugzeugen benutzt?  Ich denke ihr versteht and diesem Punkt wie Unflexibel diese Implementierung von `Car`  ist.

Im moment hat jedes unserer Autos seinen eigenen Motor und Motoren können nicht mit anderen Autos geteilt werden. Das mag zwar in dem konkreten Beispiel eines Automotors sinn machen aber man kann sich leicht andere Abhängigkeiten vorstellen die teilbar seien sollten, wie z.B. eine onboard WiFi Verbindung zum Service-Center des Herstellers. Unser Auto ist einfach nicht flexibel und es kann keinen seiner Services mit anderen Autos teilen. 

Die Probleme gehen beim Entwickeln von tests weiter. Ist es möglich neue Instanzen von `Engine` in einer Testumgebung zu erstellen? Welche Abhängigkeiten hat `Engine`?  Wovon hängen wiederum die Abhängigkeiten ab? Macht eine neue Instanz von `Engine` asynchrone requests an den Server? 
Was ist wenn unsere Klasse `Car`  Fehlermeldungen anzeigen soll wenn der Druck im Reifen niedrig ist? Wie können wir testen ob tatsächlich Fehlermeldungen ausgegeben werden wenn wir keine `Tires` Objekte innerhalb des Tests übergeben können? 

Kurz gesagt: Wir haben keine Kontrolle über verstecke Abhängigkeiten und dieser Umstand macht unser Klasse schwer testbar. 

***

Aber wie können wir die Klasse flexibel, robust und testbar machen? 
  
Ganz einfach: 

```typescript
export class Car {
  public description = 'DI';
  constructor(public engine: Engine, public tires: Tires) {
  }
  // Method using the engine and tires
  drive() {
    return `${this.description} car with ` +
      `${this.engine.cylinders} cylinders and ${this.tires.make} tires.`
  }
}
```

Unser `Car` Klasse erstellt keine eigenen Instanzen von `Engine` und `Tires`mehr. Es konsumiert diese nur noch. Wir haben somit die Abhängigkeiten von der Klasse `Car` entkoppelt und wir können jede art von Motor oder Reifen übergeben, solange diese den generellen API Anforderungen von `Engine` oder `Tires` entsprechen.

# Services und  Data Providers

## Wozu Services? 

Unsere Toure of Heroes Anwendung entwickelt sich weiter und wir fügen in der Zukunft noch weitere Komponenten hinzu. 
Mehrere dieser Komponenten brauchen einen Zugriff auf unsere Hero-Daten und wir möchten die Daten nicht immer und immer wieder kopieren um Sie allen Komponenten verfügbar zu machen. 
Stattdessen möchten wir gerne einen einzigen wiederverwendbaren  Service den wir als Abhängigkeit an unsere Komponenten übergeben können. 

## Erstellen eines HeroService 

Wir erstellen eine Klasse HeroService und exportieren Sie damit andere Sie importieren können (Commit 82826692):

```typescript
import { Injectable } from '@angular/core';

@Injectable()
export class HeroService {
  getHeroes() {
     return  [
           ....
           {id: 11, name: 'Mr. Nice'},
           {id: 12, name: 'Narco'},
         ....
     ];
  }
}
```

Wir haben eine Angular Funktion namens `Injectable`importiert und haben diese mit dem `@Injectable()`decorator angewendet. 

Dieser Decorator erstellt meta Daten über unseren Service, diese werden von Angular gebraucht um weitere Abhängigkeiten in diesen Service einzufügen. 

Im moment hat unserer `HeroService` keine  weiteren Abhängigkeiten. Wir könnten den Decorator also auch weg lassen und alles würde funktionieren. Es ist allerdings guter Stil  `@Injectable()` bei Services immer anzuwenden um unsere Services zukunftssicher zu machen und spätere Fehler vermeiden. 

## Injezieren des HeroService 

```typescript
import { Component, OnInit } from '@angular/core';
import { Hero } from './hero';
import { HeroDetailComponent } from './hero-detail.component';
import { HeroService } from './hero.service';
@Component({
  selector: 'my-app',
  template:`
    ...
  `,
  styles: [`
       ...
  `],
  directives: [ ... ],
  providers: [HeroService]
})
export class AppComponent {
  title = 'Tour of Heroes';
  heroes: Hero[];
  constructor(private heroService: HeroService) { }

  getHeroes() {
    ...
  }
}
```

Das hinzufügen der Zeilen`providers: [HeroService]` und  ` constructor(private heroService: HeroService) { }` ist alles was nötig ist um den HeroService als Abhängigkeit in unsere `AppComponent` zu injezieren. 
Wir können nun unserem `HeroService` z.B. in der  Mehtode `getHeroes`der `AppComponent` verwenden (Commit 82826692) :
```typescript
...
  getHeroes() {
    this.heroes = this.heroService.getHeroes();
  }
...
```

# Angular Injectoren - der Injector Baum

Wir haben nun bereits ein grundlegendes Verständnis für DI und die Anwendung von DI. Wir wissen jedoch noch nicht wie DI in Angular nun konkret funktioniert und was eigentlich passiert wenn wir wie im Beispiel weiter oben den HeroService in die AppComponent Injezieren. 

## Injector Baum

Wenn ein Service als `Provider`in einer Komponente registriert wird, erhält diese Komponente eine *neue Instanz* des Services, ein **Singleton**. Alle Kind-Komponenten dieser Komponente haben ebenfalls Zugriff auf diese Instanz und müssen deshalb keine neue Instanz erstellen. Das heißt dann, wenn ein Service im `HeroesApp` (s. untere Abbildung) registriert wird, steht eine Instanz dieses Services in der **gesamten** Applikation zur Verfügung. Wenn allerdings `HeroesListComponent` eine eigene Instanz des gleichen Services erstellt, wird die hierarchisch oberere Instanz überschrieben mit der unteren.

![Komponenten-Baum-Struktur](https://raw.githubusercontent.com/wiki/jkonert/ng2-tutorial-de/05services/Screen_Shot_2016-06-13_at_2.29.58_PM.png)

## Beispiel für Nicht-Singleton Services

Es macht nicht immer Sinn, dass sich mehrere Komponenten den gleichen Service als Singleton teilen. Ein Anwendungsfall dafür wäre, wenn mehrere Heroes gleichzeitig editierbar sind, die Editierung bestätigt oder abgebrochen werden kann, und in den alten Zustand zurückgekehrt wird.

# Fazit

* Services sind dazu da, unserer App Daten (in der Regel durch AJAX-Aufrufe und Zurückgeben eines `Promise`) bereitzustellen.
* Services werden mittels `Dependency Injection` an unsere Komponenten übergeben, indem sie als `Provider` registriert werden.
* Dessen Kind-Komponenten haben automatisch Zugriff auf das gleiche `Singleton`.
* Services können eigene Dependencies haben und benötigen dafür den Decorator `@Injectable`.
