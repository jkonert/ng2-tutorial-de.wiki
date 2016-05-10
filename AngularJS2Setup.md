# AngularJS 2 Setup (mit TypeScript und WebStorm)

## Inhalt:
- [AngularJS 2 mit WebStorm](#anguarjs-2-mit-webstorm-installation)
- [Setup](#setup)
- [Hello world und Namenskonventionen](#hello-world-als-erste-angularjs2-komponente)
- [Starten](#starten)
- [Debugging](#debuggen)
- [Hilfreiche Links](#hilfreiche-links)

## AnguarJS 2 mit WebStorm: Installation
Installieren Sie [NodeJS](https://nodejs.org/) und anschließend [WebStorm](https://www.jetbrains.com/webstorm/download/) (Version 2016). `node`und `npm`sind nun als neue Kommandos in Ihrem Terminal verfügbar. Wenn nicht, stellen Sie sicher, dass `node` in Ihrer $PATH Umgebungsvariable ist (Windows).

## Setup
Legen Sie ein neues Projekt an vom Typ _empty project_ .  
![webstorm-01](/uploads/3031aeb9a36d3d11c8b6aaadfcdbae0b/webstorm-01.png)
![webstorm-02](/uploads/7c7769791000d10e2e886fa4a878b657/webstorm-02.png)

Legen Sie nun im Hauptverzeichnis Ihres neuen Projektes nacheinander drei neue Dateien an: package.json, tsconfig.json und typings.json. Diese sind für Folgendes:
### package.json
Die Datei enthält die wesentlichen Projektinformationen für node.js. Der Paketmanager `npm`ließt daraus aus, welche Abhängigkeiten (dependencies) Ihr Projekt hat. Kopieren Sie den folgenden Dateiinhalt in die package.json. (Commit 2374358c )
```javascript
{
  "name": "angular2-quickstart",
  "version": "1.0.0",
  "scripts": {
    "start": "tsc && concurrently \"npm run tsc:w\" \"npm run lite\" ",
    "tsc": "tsc",
    "tsc:w": "tsc -w",
    "lite": "lite-server",
    "typings": "typings",
    "postinstall": "typings install"
  },
  "license": "MIT",
  "dependencies": {
    "angular2": "2.0.0-beta.15",
    "systemjs": "0.19.26",
    "es6-shim": "^0.35.0",
    "reflect-metadata": "0.1.2",
    "rxjs": "5.0.0-beta.2",
    "zone.js": "0.6.10"
  },
  "devDependencies": {
    "concurrently": "^2.0.0",
    "lite-server": "^2.2.0",
    "typescript": "^1.8.10",
    "typings":"^0.7.12"
  }
}
```
**Was steckt darin?** Die Datei enthält im JSON Format zunächst Metadaten (name, description..). Weiter unten die Abhängigkeiten (dependencies). Diese werden später (nicht jetzt!) auf der Konsole mit `npm install`durch npm aus der Datei ausgelesen und entsprechend heruntergeladen und als Module für Ihr Projekt installiert. 

Unter *scripts* geben Sie in *start* die Kommandos an, welche bei einem `npm start`ausgeführt werden sollen. Das sind hier einige. Mit `tsc`wird der TypeScript Kompiler gestartet, um  aus .ts Dateien .js Dateien zu machen. Außerdem sollen parallel (concurrently) in extra Threads über npm run tsc:w und npm run lite die beiden Skripte für den TypeScript-Kompiler im Bobachtungsmodus und der Webserver lite gestartet werden. Damit wird bei jeder Änderung einer .ts Datei automatisch die passende .js Datei aktualisiert. Der Webserver lite-server ist praktisch für AngularJS, da er auch mit dem Routing richtig umgehen kann (dazu später mehr).

Die *devDependencies* geben Module an, die nur während der Entwicklung nötig sind, nicht aber im Produktivbetrieb. TypeScript wird nicht benötigt für den Betrieb, da dann schon alle Dateien als .js vorliegen. Ebenso der Test-Webserver lite-server. Zu den Typings kommen wir gleich.


### tsconfig.json
Mit dieser Datei steuern Sie das Verhalten Ihres TypeScript Kompilers. Liegt keine solche Datei vor, werden die Standardeinstellungen benutzt.
Folgenden Inhalt geben Sie für unser AngularJS Tutorial an: (Commit 4f884113 )
```javascript
{
  "compilerOptions": {
    "target": "es5",
    "module": "system",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": false
  },
  "exclude": [
    "node_modules",
    "typings/main",
    "typings/main.d.ts"
  ]
}
```
**Was steckt dahinter?** Mit *exclude* im unteren Teil werden alle von npm installierten Module in node_modules ausgeschlossen, sowie die installierten Typings (dazu gleich mehr). Im oberen Teil werden Kompiler-Optionen angebenen. Interessant ist *target*, womit Sie angeben ob sie ECMAScript5 (es5) oder ESCMAScript6 (es6) als Ausgabe-JavaScript in den .js Dateien haben wollen. Mit *module* wählen Sie das System mit welchem Sie die Modularisierung umsetzen möchten. Nur ECMAScript6 bringt nativ Modularisierungs-Unterstützung über import/export mit, für ECMAScript5 nutzen wir hier [SystemJS](https://github.com/systemjs/systemjs), daher steht hier "system".

### typings.json
Vermutlich ist Ihnen in der *package.json* der script-Abschnitt "postinstall" aufgefallen. Dieser weißt npm an, nach der Installation aller Abhängigkeiten (mittels npm install) dieses Kommando auszuführen. In den devDependencies wurde das Modul typings installiert. Nun wird es direkt nach der Installation mittels postinstall ebenfalls ausgeführt (typings install).

Typings ist ein Modul, welches für npm-JavaScript-Module die Information nachläd, welche Datentypen Parameter und Rückgaben von JavaScript-Modulen haben. Das ist eine wichtige Information für Ihre Entwicklungsumgebung WebStorm, um in TypeScript Warnungen anzuzeigen, wenn Sie bspw. ausversehen einen String statt einer Number übergeben. Für sehr viele .js-Frameworks gibt es fertige Typings zum Download, die das Modul typings automatisch herunterladen kann (und im Verzeichnis typings ablegt).

Die Datei *typings.json* konfiguriert typings Verhalten und gibt an, welche Typings alle geladen werden sollen. Schreiben Sie folgendes da rein: (Commit 2ff4e772 )
```javascript
{
  "ambientDependencies": {
    "es6-shim": "github:DefinitelyTyped/DefinitelyTyped/es6-shim/es6-shim.d.ts#7de6c3dd94feaeb21f20054b9f30d5dabc5efabd",
    "jasmine": "github:DefinitelyTyped/DefinitelyTyped/jasmine/jasmine.d.ts#5c182b9af717f73146399c2485f70f1e2ac0ff2b"
  }
}
```
**Was steckt dahinter?** In dieser Datei werden bisher nur zwei Typings angegeben zur Installation. *es6-shim* ist ein Modul, welches in unserer package.json installiert wurde und ECMAScript6 Fähigkeiten auf Clientseite (Browser) so weit wie möglich injeziert, wenn dieser bisher nur ECMAScript5 versteht. Jasmine ist ein Modul für Unit-Tests, das wir ggf. später nutzen.

**Führen Sie nun auf der Konsole im Projektordner `npm install` aus**. 
Es werden alle dependencies-Module und devDependencies-Module installiert und anschließend *postinstall* ausgeführt, was die Typings läd. Fertig.
Ihr Ordner-Inhalt sollte nun ca. so aussehen (bis auf die .gitignore Dtei):  
 ![webstorm-dateien](/uploads/d1d3f90efe237504aa496ba2f72b286a/webstorm-dateien.png)

## Hello World als erste AngularJS2-Komponente
Das Setup ist nun fertig. Legen Sie jetzt einen Ordner `app`an und darin eine Datei `app.component.ts`. An der Endung sehen Sie: Es wird die erste TypeScript-Datei, die Sie schreiben.

>  **Namenskonventionen**
> Um Probleme mit Groß/Kleinschreibung in GIT zu vermeiden, schreiben Sie alle Dateinamen klein. Nutzen Sie eine datei pro Komponente (od. Klasse). Die Klassennamen sind CamelCase. Benennen Sie die passende Datei dazu in lower-dash-case. Beispiele: AppComponent, HeroDetailComponent, HeroInterface werden zu app.component.ts, hero-detail.component.ts, hero-interface.ts. Ein ".component" schreiben Sie im Namen dazu, um zu signalisieren, dass es eine ng2-Komponente ist.

Kopieren sie folgenden Code für Ihre erste Hello World Komponente in die app.component.ts: (Commit 142238b0 )
```typescript
import {Component} from 'angular2/core';

@Component({
    selector: 'helloworld-app',
    template: '<h1>Your First Angular 2 App</h1>'
})
export class AppComponent {

    constructor() {
        // nothing yet
    }
}
```
**Was steckt dahinter?** AngularJS liefert schon diverse Komponenten mit. So auch die Annotation (Decorator) `@Component`, welcher über import aus dem Angular-Core geladen wird. Angular-Komponenten sind nicht anderes als normale Klassen (hier class AppComponent). Den Namen können Sie frei wählen; bspw. auch class HelloWorldComponent. Die Besonderheiten von Angular kommen zum Tragen durch die Verwendung der Annotation. Bei @Component geben Sie ein Konfigurations-Objekt an, welches die Attribute selector und template enthält. Mit selector geben Sie an, welcher Tag (Direktive) im HTML-Dokument später durch diese Komponente ersetzt wird (hier im Beispiel `<helloworld-app></helloworld-app>`). Das *template* gibt an, was an diese Stelle rerendert werden soll (hier nur eine Überschrift). Später sehen Sie, dass Sie leicht Daten zwischen ihrer Klassen-Instanz (einer AppComponent) und dem Template hin/her geben können und so Ausgaben im HTML an Attribute Ihrer Komponenten-Instanzen gebunden werden.

### WebStorm erkennt TypeScript und schlägt Kompilieren vor
![webstorm-ts-frage](/uploads/82f9b878d99dece153f5d35ce1e4a2d4/webstorm-ts-frage.png)  
WebStorm möchte den eigenen TypeScript-Kompiler aktivieren und fragt danach. Das ist praktisch, da so alle .ts Änderungen auch gleich nach .js kompiliert werden. Sie könnten nun aus unserer package.json die TypeScript-Kompiler wieder herausnehmen, wenn Sie ausschließlich WebStorm verwenden würden, doch lassen Sie das zunächst unverändert, auch wenn WebStorm nun bereits direkt .ts Datein nach .js kompiliert. Ihre tsconfig.json wird von WebStorm berücksichtigt.


...to be continued...
## Starten

## Debuggen

## Hilfreiche Links
Diese ersten Schritte mit AngularJS2 basieren auf dem [Quickstart Tutorial](https://angular.io/docs/ts/latest/quickstart.html) und gehen darüber hinaus.