# AngularJS 2 Setup (mit TypeScript und WebStorm)

## Inhalt:
- [AngularJS 2 mit WebStorm](#anguarjs-2-mit-webstorm-installation)
- [Setup](#setup)
- [Hello world und Namenskonventionen](#hello-world-als-erste-angularjs2-komponente)
- [Bootstrapping und Starten](#bootstrapping-und-starten)

- [TSLint](#tslint)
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

Kopieren sie folgenden Code für Ihre erste Hello World Komponente in die **app.component.ts**: (Commit 142238b0 )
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

## Bootstrapping und Starten
Bootsrapping ist das Einbetten und Starten einer Anwendung in eine bestimmten Ausführungskontext. In unserem Falle ist es ein *Web-Kontext für den Browser* (ein anderes Beispiel wäre bspw. eine Laufzeitumgebung auf dem Smartphone, bspw. mittels [Cordova](http://ngcordova.com/)). Um eine saubere Trennung zu haben, schreiben wir die wenigen Zeilen des Bootstrapping in eine neue Datei **main.ts** (Commit  00e0b620):
```typescript
import {bootstrap}    from 'angular2/platform/browser';
import {AppComponent} from './app.component'; 

bootstrap(AppComponent);
```
Der Botstrapper für den Browser ist im AngularJS2-Core dabei und braucht als Parameter nur unser Haupt-Komponente.

Damit die Angular-Anwendung nun auch im Browser startet, wird der Aufruf der `main.ts` in eine **index.html** eingebettet (komplette Datei im Commit 4c300294):
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    …
    <!-- 1. Load libraries -->
    …
    <script src="node_modules/systemjs/dist/system.src.js"></script>
    …
    <script src="node_modules/angular2/bundles/angular2.dev.js"></script>

    <!-- 2. Configure SystemJS --> 
    <script>
        …
        System.import('app/main')
                .then(null, console.error.bind(console));
    </script>
</head>

<!-- 3. Display the application -->
<body>
<helloworld-app>Loading...</helloworld-app>
</body>
</html>
```
Bei den Bibliotheken (Libraries) werden im wesentlichen AngularJS2 und SystemJS geladen. Wie wir in der `tsconfig.json`weiter oben gesehen haben, werden alle TypeScript (.ts)-Dateien in SystemJS-kompatible Module in JavaScript kompiliert (.js). SystemJS kann diese dann Laden. Im Konfigurationsteil (2. Configure) der index.html wird SystemJS angewiesen die Datei `app/main.js`zu laden.  Endung .js wird weggelassen, da die automatisch ergänzt wird.
Schritt 3. (3.Display) hat im Body den Tag unserer neuen Direktive `<helloworld-app>`angegeben, welchen wir uns in unserer **app.component.ts** im Decorator `@Component`als **selector** ausgesucht haben. Die komplette index.html läd noch einige weitere JavaScript-Dateien für Rückwärtskompatibilität älterer Browser und kann im Commit 4c300294 heruntergeladen werden.
> **Zusammenfassung**
> 1. index.html läd die Bibliotheken SytemJS und AngularJS
> 2. SystemJs läd dann die main.js
> 3. main.js läd via Bootstrapping die app.component.js
> 4. AngularJS setzt die app.component mittels Ihres Templates an der Stelle der index.html ein, wo der selektor (<helloworld-app>) bisher steht.
> ![webstorm-files](/uploads/b4a264ed1af070b03270d1ccb51fd424/webstorm-files.png)

### Etwas CSS für Styling
Die Tour-of-Heroes kommt mit ein wenig Standard-CSS daher, damit die Seite hübscher aussieht (Commit 6f930b3e). Legen Sie die styles.css ins Hauptverzeichnis des Projektes neben die index.html und binden Sie diese dort ein (bereits geschehen, wenn Sie den Repository-Code verwenden).

### Eigentliches Starten
1. Entweder auf der Konsole via `npm start`im Projektordner. Dies führt die in der package.json angegebenen Kommandos aus (tsc kompilierung, starten des Webservers und öffnen eines Browserfensters), oder
2. aus WebStorm heraus: Die index.html Datei öffnen und aus dem Overlay-Menü einen der Browser auswählen.
![webstorm-start-html](/uploads/18fb890003cc2f0ed67f20631dd73e47/webstorm-start-html.png)


> **Fehlermeldungen?**
> Dann fügen Sie einen `<base href="/">`Tag in den Kopfteil Ihrer index.html ein, ggf. muss der Pfad auch */<projektverzeichnis>* lauten (Ersetzen Sie *<projektverzeichnis>* durch Ihren Projektnamen in Webstorm)
  

![chrome-jb-startup](/uploads/0e741d3f41b01e0e9614c6bb84922ec9/chrome-jb-startup.png)
  

:monkey: **Ihre erste Anwendung läuft!**


# Ergänzungen

## TSLint
Ein Linter gibt Hinweise zur Code-Qualität und markiert Inhalte für Sie, bei denen Ihr Code von der Konvention (Vorgabe) abweicht. Welche Vorgaben Sie einhalten wollen, können Sie konfigurieren. Für das AngularJS2-Projekt bietet sich folgende Konfigurationsdatei tslint.json im Ihrem Projektordner an (Commit 2f399ece):
```javascript
{
    "rules": {
        "class-name": true,
        "comment-format": [
            true,
            "check-space"
        ],
        "indent": [
            true,
            "spaces"
        ],
        "no-duplicate-variable": true,
        "no-eval": true,
        "no-internal-module": true,
        "no-trailing-whitespace": false,
        "no-var-keyword": true,
        "one-line": [
            true,
            "check-open-brace",
            "check-whitespace"
        ],
        "quotemark": [
            false,
            "double"
        ],
        "semicolon": [
            true,
            "always"
        ],
        "triple-equals": [
            true,
            "allow-null-check"
        ],
        "typedef-whitespace": [
            true,
            {
                "call-signature": "nospace",
                "index-signature": "nospace",
                "parameter": "nospace",
                "property-declaration": "nospace",
                "variable-declaration": "nospace"
            }
        ],
        "variable-name": [
            true,
            "ban-keywords"
        ],
        "whitespace": [
            true,
            "check-branch",
            "check-decl",
            "check-operator",
            "check-separator",
            "check-type"
        ]
    }
}
```
Genaue Hinweise zu den möglichen Optionen und EInstellungen des TSLinters finden Sie unter https://github.com/palantir/tslint .  

**In WebStorm** muss die Verwendung des TSLint noch aktiviert werden. **File-Settings->TypeScript->TSLint->Search for tslint.json**  
Anschließend sehen Sie durch WebStorm Hinweise des TSLinters in Ihrem Editor, wie im folgenden Beispiel:
![webstorm-tslint](/uploads/9e535209a8552d63c35e7c2f6e7c5617/webstorm-tslint.png)

## Debuggen
WebStorm bietet integriert einen [Debugger für TypeScript an](https://www.jetbrains.com/help/webstorm/11.0/debugging-typescript.html
). Die Herausforderung ist dabei, dass Sie Haltepunkte (Breakpoints) in Ihrem TypeScript-Code setzen, jedoch im Browser JavaScrript ausgeführt wird. Damit das funktioniert, unterstützt WebStorm die nutzung sog. .map Dateien, die beim ts-js-Kompilieren mit erstellt werden.

1. Legen Sie eine Neue Run-Konfiguration an (siehe Bild)  
![webstorm-debugging](/uploads/495beb9e23f0c6fd880e7fb3e28ba58e/webstorm-debugging.png)
2. Starten Sie dann die Ansicht im Browser über Run-Debug. **Achtung**: In Chrome muss noch die IntelliJ-Erweiterung für Debugging installiert werden.
![webstorm-debugging-start](/uploads/18edc190c797571cdab671831db09208/webstorm-debugging-start.png)
3. Chrome wartet dann darauf, dass Sie anhand Ihrer Haltepunkte in WebStorm debuggen bzw. den Code weiterlaufen lassen.
![webstorm-debugging-chrome-wait](/uploads/91f93a28e4f449f8f1a01cf10fe34c31/webstorm-debugging-chrome-wait.png)

## Hilfreiche Links
Diese ersten Schritte mit AngularJS2 basieren auf dem [Quickstart Tutorial](https://angular.io/docs/ts/latest/quickstart.html) und gehen darüber hinaus.