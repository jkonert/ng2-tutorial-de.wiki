#Routing - Routing in Angular 2#
Anmerkungen: anders als unser Vortrag basiert dieser Wiki-Eintrag nicht
auf dem RC1 Router von Angular 2, sondern auf dem Router "3.0.0-beta.1".

Wir haben basierend auf unserem ursprünglichen Branch einen neuen Branch angelegt und unsere Tour of Heroes mit
dem neuen Router realisiert: [f954d07](https://github.com/jkonert/ng2-tutorial-de/commit/f954d07839e71501745b1e60df5f7faa0ea942c3)  
Die Versionsnummer "3.0.0-beta.1" lässt darauf schließen, dass zumindest grundlegendes (hoffentlich)
nicht mehr geändert wird.

## Inhalt:##
- [Was ist Routing?](#was-ist-routing?)
- [Vorbereitungen](#vorbereitungen)
- [Routes/RouterConfig](#routes-routerconfig)
- [Router](#router)
- [ActivatedRoute-Params](#activatedroute-params)
- [Anhang](#anhang)



## Was ist Routing?##
### Routing ist laut Wikipedia###
- die Wegfindung von Datenpaketen in einem Netzwerk...
- die Streckenfindung mit einem Navigationssystem...
- einen Vorgang der Leiterplattenentflechtung...

## Vorbereitungen##
<br>
**package.json -> dependencies**
```javascript
"@angular/router" : "3.0.0-beta.1"
```


**index.html -> head**
```html
<head>
          <base href="/">
</head>
```

**index.html -> map**
```html
'@angular/router'  :  'node_modules/@angular/router'
```

**index.html -> packages**
```html
'@angular/router'  :  {main: 'index.js'}
```

zugehöriger commit: bd6a950
## Routes-RouterConfig##
<br>
**heroes.routes.ts**
```javascript
import { RouterConfig }          from '@angular/router';
import { HeroesComponent }                  from './heroes.component';
import { HeroDetailComponent }              from "./hero-detail.component";
import { NewHeroDetailComponent }           from "./new-hero-detail.component";


export const HeroesRoutes: RouterConfig = [
    {path: 'heroes',   component: HeroesComponent},
    {path: 'hero/:id', component: HeroDetailComponent},
    {path: 'newHero',  component: NewHeroDetailComponent}
];
```
In dieser Datei definiert man die paths/routes und welche Component über diese
erreicht wird. Man tut dies in dem man eine const, vom Typ RouterConfig erstellt, welche man anschließend exportiert.

<br>

**heroes.routes.ts**
```javascript
import { provideRouter, RouterConfig } from '@angular/router';
import {HeroesRoutes} from "./heroes.routes";

export const routes: RouterConfig = [
    ...HeroesRoutes
];

export const APP_ROUTER_PROVIDERS = [
    provideRouter(routes)
];
```
In der Datei app.routes.ts man expandiert man die const HeroesRoutes, mittels des ES6 Spread-Operatos
siehe auch: https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Operators/Spread_operator

In unserem Fall macht es vielleicht keinen Sinn die HeroesRoutes nicht direkt in der app.routes.ts zu definieren,
weil wir derzeit keine anderen routes haben, aber man sollte immer die größtmögliche lose Kopplung anstreben.
Weiteres hierzu im Anhang.

zugehöriger Commit: c486ca0



<br>

**main.ts**
```javascript
bootstrap(AppComponent, [HTTP_PROVIDERS,APP_ROUTER_PROVIDERS]);
```
Da die APP_ROUTER_PROVIDERS auch ein Service ist, lässt man sie gleich zum Start der App bootstrapen.

<br>

**Template der Main-Component**
```javascript
<h1 class="title">Component Router (New)</h1>
   		<nav>
     			<a [routerLink]="['/heroes']">Heroes</a>
   		</nav>
<router-outlet></router-outlet>
```
In dem Template der Main-Komponente bindet man das Router-Outlet ein.
An diese Stelle im Template werden dann die über Routes aufgerufenen Seiten geladen.

Es ist so, dass das router-outlet das Standard Router-Outlet ist.
Man kann sich auch ein Custom-Router-Outlet erstellen.
Beispiel: https://github.com/hasanhameed07/angular2-dashboard-starter/blob/master/src/app/shared/directives/custom-router-outlet.ts
Dieses bindet man dann mit dem zuvor definierten Selector in ein Template ein.
Für das Beispiel oben wäre das: 
```html
<custom-router-outlet></custom-router-outlet>
```

## Router##

Nun stellt sich die Frage, wie nutze ich den Router in meiner Applikation?

**heroes.component.ts (Auszug)**
```javascript
import { Router } from '@angular/router';
constructor(
   ...,
   private router: Router) {}

onSelect(hero: Hero) {
   this.router.navigate( ['/hero', hero.id] );
}
```
zugehöriger Commit: 3ad865c

Man ruft im Rumpf der Funktion onSelect(...), die Funktion navigate des Routers, welchen man zuvor im Konstruktor injiziert auf.
Diese Methode erwartet eine Route in Form eines Strings, welche man dynamisch hält in dem die id des Heroes verwendet,
welche man zunächst als Parameter der Funktion onSelect übergeben hat. Das Ergebnis ist, dass, wenn der Nutzer auf einen Hero klickt,
die Hero-Detail-Seite (HeroDetailComponent) geladen wird.

Wie verhält es sich aber nun, wenn ein Nutzer unserer App/Seite sich eine Heroe-Detail-Seite gebookmarked hat und
diese später aufruft?
Beispielsweise: /hero/42
Da es in diesem Fall nicht so ist, dass man die id des Heroes zur Laufzeit aus einem Heroe-Objekt auslesen kann,
muss man anders vorgehen.

<br>

**heroes.routes.ts (Auszug)**
```javascript
{path: 'hero/:id', component: HeroDetailComponent},
```
Beim Auruf von /hero/42 soll die Hero-Detail-Seite (HeroDetailComponent) des Heroes mit der id 42 geladen werden.
Angular 2 bietet für diesen UseCase die Klasse ActivatedRoute aus dem Package angular/router an.

## ActivatedRoute-Params##

<br>

**hero-detail-component.ts(Auszug)**
```javascript
import {Router, ActivatedRoute} from '@angular/router';
...
constructor(private router:Router,private route: ActivatedRoute,private heroService:HeroService) {};
...
ngOnInit() {

       this.sub = this.route.params.subscribe(params => {
           let id = +params['id'];
           this.heroService.getHero(id).then(hero => this.hero = hero)
       });
};
...
```
zugehöriger Commit: 6275c6f

Das Objekt route des Typs ActivatedRoute stellt ein Observable zur Verfügung,
auf welches man mit .params Zugriff hat.
Man "subcribed" dieses Observable und liest mittels +params['id']
diese id aus und ruft mit ihr als Parameter auf dem heroService die Funktion getHero auf,
welche einem den gewünschten Hero zur Verfügung stellt. Das + vor params[...] sorgt dafür, dass der String in eine Number
umgewandelt wird.

## Anhang##

Ich hatte euch ja bereits ein paar Beispiele genannt, welche man mit Routes realisieren kann.
(navigateToYoungestHero(),navigateToRandomHero())
Nun noch ein paar weitere Beispiele welche man realisieren könnte:
Unsere Helden besitzen Waffen, deren Name im Attribut favoriteWeapon gespeichert wird.

Nehmen wir nun mal an die Helden wollen sich untereinander anhand ihrer Waffenstärke vergleichen.
Da man eine Metrik braucht, um etwas vergleichen zu können definiere ich einfach mal die Metrik Power,
wobei die Power natürlich proportional zur Mächtigkeit der Waffe ist.

Modellieren wir für die Waffen eine eigene Klasse:


**weapon.ts (Gedankenbeispiel)**
```javascript
export class Weapon{

  private id:number;
  private name:string;
  private power:number;
  ...
}
```
Nun ändern wir den Typ des Attributs favoriteWeapon, der Klasse Hero, von string in Weapon.
In diesem Szenario ist es nun so, dass wir eine weitere Klasse haben, welche auch auf Seiten dargestellt werden sollen.

Ihr erinnert euch vielleicht, dass ich im Teil "Routes" erwähnt habe, dass es in unserem eigentlichen Szenario nicht so viel Sinn macht,
die HeroesRoutes in eine eigene Datei auszulagern, weil es ja bis dato die einzigen Routes waren, die wir benötigten.

Nun ist es aber so, dass wir auch neue Components erstellt haben, welche wir über routes erreichbar machen wollen.
- [WeaponsComponent - Übersicht aller Waffen bzw. bestimmter Waffe]
- [WeaponDetailComponent - Detailseite zu einer spezifischen Waffe]
- [NewWeaponDetailComponent - Detailseite zur Erstellung einer neuen Waffe]

Die Routes zu diesen Components definieren wir in einer eigenen Datei, WeaponsRoute.ts, welche wir analog zur HeroesRoutes.ts erstellen:

**heroes.routes.ts (Gedankenbeispiel)**
```javascript
...
export const HeroesRoutes: RouterConfig = [
    {path: 'weapons',   component: WeaponsComponent},
    {path: 'weapon/:id', component: WeaponDetailComponent},
    {path: 'newWeapon',  component: NewWeaponDetailComponent}
];
...
```


**app.routes.ts (Gedankenbeispiel)**
```javascript
...
export const routes: RouterConfig = [
    ...HeroesRoutes,...WeaponsRoutes
];
...
```
Diese Datei wird auch in der app.routes.ts expandiert.
Nun macht es absolut Sinn, dass wir nicht alle Routes in der app.routes.ts definieren, sondern strikt zwischen Weapon Routes und Hero Routes trennen.

Da wir eine Metrik für die Waffenstärke eingeführt habe, können wir Waffen untereinander anhand der Stärke vergleichen.
Das gibt uns die Möglichkeit weitere Logik in unsere Applikation einzubauen und diese über Routes erreichbar machen.

mögliche Logik bzw. Routes

**Heroes.Routes.ts (Gedankenbeispiel)**
```javascript
...
{path: 'heroes',   component: HeroesComponent},
{path: 'hero/:id', component: HeroDetailComponent},
{path: 'newHero',  component: NewHeroDetailComponent},
{path: 'hero/:id/weapon', component: WeaponDetailComponent},
{path: 'hero/:id/heroesWithBetterWeapons', component: HeroesComponent},
{path: 'heroes/heroWithMostPowerfulWeapon',   component: HeroDetailComponent},
...
```
Es ist sinnvoll die Routes sinnvoll zu wählen. Man spricht auch von "sprechenden URLs".

Das praktische ist, dass wir bereits erstellte Components wieder verwenden können.
Wir müssen die geladene/n Waffe/n anhand der Route einschränken. Die Info auf welcher Route wir uns befinden und welche Waffe/n somit
geladen werden soll/en können wir mittels der ActivatedRoute auslesen. Siehe: ActivatedRoute bzw. params
