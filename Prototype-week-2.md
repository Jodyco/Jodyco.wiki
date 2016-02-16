## Arduino Code voor knipperen LED

    // Een variabel vullen met de pin waar de led op aangesloten zit
    int ledje = 13;

    // De setup doorlopen om de pin's in te stellen
    void setup() {
      // De ledpin instellen als output
      pinMode(ledje, OUTPUT);
    }

    // Een loop instellen die de hele tijd doorlopen wordt 
    void loop() {
      // Het voltage 'hoog' wegschrijven naar het ledje
      digitalWrite(ledje, HIGH);
      // 20 milliseconde wachten
      delay(20);
      // Het voltage 'hoog' wegschrijven naar het ledje
      digitalWrite(ledje, LOW);
      // 20 milliseconde wachten
      delay(20);
    }

## Wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing?
* Lichtsensor waar beide devices op reageren, zodat ze tegelijk starten
* Geluidsensor waar beide devices op reageren, zodat ze tegelijk starten
* Timer, om beide apparaten tegelijk te laten starten
* Nabijheidssensor, als er iets in de buurt komt, dan gaan beide led's aan


## Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino?
**Overeenkomst**
* Programmeerbaar via de computer
* Beide apparaten hebben een intern geheugen om programma's te onthouden
* De mogelijkheden zijn oneindig 
    'The sky is the limit' - Job

**Verschillen**
* Edison is niet uitbreidbaar met sensoren
* De Arduino is alleen maar een printplaat, en heeft andere componenten nodig om een functie uit te kunnen voeren.
* Edison is makkelijk te programmeren d.m.v. drag-and-drop en plaatjes, de Arduino is iets lastiger via Java te programmeren.

## In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?
Wij zouden de Q Edison gebruiken voor snelle en makkelijke tests, omdat dit apparaat makkelijk te programmeren is en omdat hij standaard uitgerust is met sensoren en led's.
De Arduino zouden wij gebruiken wanneer je complexere prototypes zou moeten bouwen, waar de Q Edison elementen mist, kan je dit met Arduino vaak wel.


***

### Sensoren (Coen)
* SEN-12642 - [Sound Detector](https://www.sparkfun.com/products/12642) $10,95
* SEN-13285 - [PIR](https://www.sparkfun.com/products/13285) $9,95