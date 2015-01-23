# Übungen OSC

## Allgemein

* Ihr braucht die OscP5 Library. Bei Processing 3 kann man diese direkt aus dem Programm installieren.
 

## Beispiel

Schaut Euch die Sketche zu **sender** / **receiver** an: https://github.com/allesblinkt/udk-ws14/tree/master/osc


## Eure Werte

Versucht das Senden der Werte in Euren Sketch einzubauen, der die Sensorwerte vom Arduino liest.

Genauso solltet Ihr auch versuchen Werte in den Sketches zu empfangen, die die Oberfläche generieren.

Wenn Ihr keinen Sensor habt, versucht andere Werte zu übertragen. Das können berechnete Signale sein oder auch einfache Sachen wie die Mausposition.


### Nachrichten

Die Nachrichten die geschickt werden sollten schon einen sinnvollen Namen haben, wie z.B. `/benjamin/brightness`. 

### Normalisierung

Versucht Erue Werte zu normalisieren. Das heisst der übertragene Wert soll **0.0** sein, wenn der Sensorwert das Minimum hat, **1.0** beim Maximum. Bei manchen Werten kann auch ein Bereich von **-1.0** bis **1.0** sinnvoll sein.