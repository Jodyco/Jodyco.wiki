## ToDo
* Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.
   * laat bij beiden de LED snel knipperen
   * laat bij beiden de LED een morse-code bericht uitzenden
   * wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing

* Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino? Elke student beschrijft één verschil of overeenkomt.
* Als team: In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?

## Definition of Done
code voor het knipperen van de LED in de Arduino, met commentaar
individueel: een korte beschouwing van wanneer jij voor een Arduino zou kiezen en waarom

### Arduino Code voor knipperen LED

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