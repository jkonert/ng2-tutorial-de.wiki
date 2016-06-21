# 03 Struktur- und Attributdirektiven #

## Inhalt ##
- [Eine Einführung in Direktiven](#eineeinführungindirektiven)
- [Attributdirektiven](#attributdirektiven)
    - [ngClass](#ngclass)
    - [ngStyle](#ngstyle)
- [Strukturdirektiven](#strukturdirektiven)
    - [ngIf](#ngif)
    - [ngSwitch](#ngswitch)
    - [ngFor](#ngfor)
- [hilfreiche Links](#hilfreiche-links)

<br><br>

---

<br>

## Eine Einführung in Direktiven ##
Direktiven sind in Angular 2 für das Erstellen, Verändern und Interagieren mit HTML Elementen im DOM verantwortlich. Eine Direktive ist meistens direkt mit einem Element verknüpft und oft wird das Element selber sogar als Direktive benannt. 

Wenn Angular eine solche Direktive in einem Template findet, wird eine neue Instanz der entsprechenden Direktiven Klasse instanziert und ihr der zugehörige Teil des DOM zugewiesen (der Gültigkeitsbereich/Scope wird darauf beschränkt).

So können beispielsweise eigene HTML Tags (bspw.: <my-directive>) verwendet werden um Direktiven damit zu assoziieren und so in Templates eigenen Direktiven als Erweiterung für HTML zu verwenden. 

#### Direktiven werden in drei Kategorien aufgeteilt: ####

**Komponenten** <br>
Kombinieren Programmlogik mit HTML Templates um Programmteile darzustellen. Komponenten werden in der Regel als HTML Elemente repräsentiert. Sie stellen kleine Teile eines Programmes dar und werden innerhalb einer Angular-Anwendung an vielen Stellen verwendet.

**[Attributdirektiven](#attributdirektiven)** <br>
Dienen der Veränderung von HTML Elementen, Attributen, Eigenschaften und Komponenten als auch der Überwachung von Änderungen an selbigen. Sind meisten als HTML-Attributen repräsentiert und haben daher auch ihren Namen.

**[Strukturdirektiven](#strukturdirektiven)** <br>
Dienen der Veränderung des HTML-Layouts. Typischerweise durch hinzufügen, entfernen oder manipulieren von HTML-Elementen und deren Kindern.

<br><br>

---

<br>

## Attributdirektiven ##

Dienen der Veränderung von HTML Elementen, Attributen, Eigenschaften und Komponenten als auch der Überwachung von Änderungen an selbigen. Sind meisten als HTML-Attributen repräsentiert und haben daher auch ihren Namen.

Beispiele sind:

#### ngClass ([Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226#3ef7e3ab544a449b1644e69dbfce8b1c23808779_23_18)) ####

Fügt einem HTML-Element konditionell CSS-Klasse hinzu oder entfernt sie.
##### Beispiele: #####

```
    <div [class.special]="isSpecial">The class binding is special</div>

    setClasses() {
        let classes =  {
            saveable: this.canSave,      // true
            modified: !this.isUnchanged, // false
        }
        special: this.isSpecial,     // true
        return classes;
    }

    <div [ngClass]="setClasses()">This div is saveable and special</div>
```

#### ngStyle ([Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226#3ef7e3ab544a449b1644e69dbfce8b1c23808779_23_18)) ####
Ändert die Style Eigenschaften eines HTML-Elements äbhängig vom zugehörigen Ausdruck. 

##### Beispiele: #####
Ändert den Hintergrund von \<p> auf 'lime'.

```
    <p [style.background]="'lime'">I am green with envy!</p>
```

Ändert die 'color' des \<button> äbhängig von 'isSpecial' in entweder 'red' oder 'green'.

```
    <button [style.color] = "isSpecial ? 'red' : 'green'">Red</button>
```

<br><br>

---

<br>

## Strukturdirektiven ##
Dienen der Veränderung des HTML-Layouts. Typischerweise durch hinzufügen, entfernen oder manipulieren von HTML-Elementen und deren Kindern.

Beispiele sind:

#### ngIf ([Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226#3ef7e3ab544a449b1644e69dbfce8b1c23808779_23_18)) ####
Alle Elemente mit einer ngIf Direktive werden abhängig vom jeweiligen boolschen Ausdruck entweder vom DOM entfernt oder hinzugefügt.

##### Beispiele: #####

'template'-Syntax:

```
    <template [ngIf]="currentHero">
        <div>Hello, {{currentHero.firstName}}</div>
    </template>
```

'*'-Syntax:

```
    <div *ngIf="currentHero">Hello, {{currentHero.firstName}}</div>
```

#### ngSwitch ([Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226#3ef7e3ab544a449b1644e69dbfce8b1c23808779_23_18)) ####

Fügt dem DOM ein Element aus einer Reihe möglicher Elemente hinzu äbhängig davon welcher Ausdruck zutrifft.

##### Beispiele: #####

'template'-Syntax:

```
    <span [ngSwitch]="toeChoice">
        <template [ngSwitchWhen]="'Eenie'">Eenie</template>
        <template [ngSwitchWhen]="'Meanie'">Meanie</template>
        <template [ngSwitchWhen]="'Miney'">Miney</template>
        <template [ngSwitchWhen]="'Moe'">Moe</template>
        <template ngSwitchDefault>other</template>
    </span>
```

'*'-Syntax:

```
    <span [ngSwitch]="toeChoice">
        <span *ngSwitchWhen="'Eenie'">Eenie</span>
        <span *ngSwitchWhen="'Meanie'">Meanie</span>
        <span *ngSwitchWhen="'Miney'">Miney</span>
        <span *ngSwitchWhen="'Moe'">Moe</span>
        <span *ngSwitchDefault>other</span>
    </span>
```


#### ngFor ([Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226#3ef7e3ab544a449b1644e69dbfce8b1c23808779_23_18)) ####

Lädt ein Template je einmal pro Element aus einem interierbaren Objekt und fügt es dem DOM hinzu. Dabei wird der Kontext jedes Elementes auf es selbst beschränkt. Möglichst sollte ein „TrackBy“ zur Identifizierung der Elemente eingebunden werden um Angular den Umgang zu erleichtern und die Laufzeit zu verbessern.

##### Beispiele: #####

'template'-Syntax:

```
    <template ngFor #hero [ngForOf]="heroes">
        <li>{{hero.name}}</li>
    </template>
```

'*'-Syntax:

```

    <li *ngFor="let hero of heroes">{{hero.name}}</li>

    <div *ngFor="let hero of heroes; trackBy:trackByHeroes">
        ({{hero.id}})
        {{hero.fullName}}
    </div>
```

TrackBy (in der zugehörigen Klasse):

```
    trackByHeroes(index: number, hero: Hero) { return hero.id; }

```

<br><br>

---

<br>

## hilfreiche Links ##

https://angular.io/docs/ts/latest/guide/attribute-directives.html

https://angular.io/docs/ts/latest/guide/structural-directives.html

https://angular.io/docs/ts/latest/guide/glossary.html

zugehöriger [Commit](https://cgmgit.beuth-hochschule.de/ng2-wf/tour-of-heroes/commit/cc4795ef222801b250541d64ed2b2453379d3226) in der tour-of-heros

<br>

***Autor: Jonathan Stoye***