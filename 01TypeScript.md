# 01 Typescript

## Inhalt:
- Was ist TypeScript?
- Typings/Typsystem
- Typ "Any"
- TypeScript Transpiler
- Vererbung
- Angular JS Komponenten
- hilfreiche Links

## Was ist Typescript?
TypeScript ist eine von Microsoft entwickelte Programmiersprache, die man als SuperSet von JavaScript bezeichnen kann. Da sie die Features von ECMA Script 5 und ECMA Script 6 vereint und diese erweitert. Dadraus folgt, dass jedes gültige JavaScript Programm auch ein syntaktisch gültiges TypeScript Programm ist. 
TypeScript Dokumente werden um sie auszuführen in JavaScript kompiliert, so kann man TypeScript in jedem Browser und auch mit gängigen JavaScript Bibliotheken, wie node.js und jQuery, benutzen. 

***Besondere Features von TypeScript sind:***

**Typings**:
Variablen werden in TypeScript einem festem Typ zugewiesen, dadurch gibt es genauere Fehlermeldungen und Bugs können schneller gefunden werden. Außerdem verbessern sie die Autovervollständigung von Entwicklungsumgebungen. Fehler treten beim Benutzen von TypeScript schon beim kompilieren und nicht erst beim Ausführen des Codes auf.

**Interfaces**:
TypeScript lässt die Benutzung von Interfaces zu, dies ist besonders bei der Verwendung für AngularJS sehr hilfreich. Außerdem können dadurch Setting Objekte verwendet werden.

## Typings/Typsystem
**Boolean**
```javascript
let isDone : boolean = true;
```
**Number**
```javascript
let decimal : number = 6;
```
**String**
```javascript
let name : string = "pauline";
```
**Array**
```javascript
let list : number[] = [1,2,3];
```
**Beispiel falsche Zuweisung**

Beim Kompilieren wird ein Error geworfen, wenn einer Variable vom Typ 'String' eine Variabel vom Typ 'Number' zugewiesen wird.
```javascript
let x : number = 4;
let y : string = number; //ERROR!
```
**Beispiel automatische Typumwandlung in JavaScript**

Wenn in JavaScript ein String mit einer Number addiert wird entsteht ein neuer String ohne Fehlermeldung. Dadurch kann es zu schwerauffindbaren Bugs kommen. In TypeScript kann dies nicht passieren, da es sofort einen Fehler geben würde.
```javascript
let s  = "Hallo Welt";
let n  = 1234; 
let x = s + n //String plus Zahl geht nicht, deshalb wird die Zahl gemäß JS-Regeln umgewandelt, String "Hallo Welt1234" entsteht ohne Error zuschmeißen 
```
