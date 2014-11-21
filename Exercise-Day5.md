# Übungen 5

## Allgemein
 * Größe aller Sketche ist 600, 600
 * Sketche sollten wie folgt benannt werden **euername_5_a_1**  
   z.B. *benjaminm_5_a_1*, *benjaminm_5_b_1*, *benjaminm_5_c_1*

   Die letzte Zahl ist für mehrere Varianten einer Aufgabe gedacht...

## A - Signalanimation

Versucht verschiedene Signale zu verwenden um Elemente oder deren Eigenschaften zu animieren (Position, Drehung, Form, Farbe, etc.). Spielt mit verschiedenen Kombinationen aus verschiedenen Signalen.

Beispiele für die Signale sind:
* sineWave, squareWave, triangleWave, etc.
* mouseX, mouseY
* noise()
* ?

Einen Sketch mit den Funktionen und deren Verwendung gibt es hier: https://github.com/allesblinkt/udk-ws14/tree/master/day5/signal_exercise

## B - Signalanimation

Gleiche Aufgabe wie **A**. Versucht jedoch was passiert wenn mehrere Signal miteinander multipliziert oder addiert werden.

z.B. `mouseX + sinWave(time, 1.0) * 50.0`

## C - Signale im Raster

Benutzt die Signale um Elemente in einem Raster ([Tag 4](Exercise-Day4)) oder das Raster selbst zu manipulieren.