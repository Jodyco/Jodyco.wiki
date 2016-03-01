Ik heb gekozen om aan de slag te gaan met de lichtsensor. 

![Lichtsensor](http://miniimg1.rightinthebox.com/images/384x384/201501/xputkj1421921119050.jpg)

**Wat heb je nodig om de sensor te laten werken?**

Om de sensor te laten werken heb je nodig:
- Lichtsensor
- Arduino
- Kabeltjes
- Breadboard
- Code (+ Laptop & USB-kabel)

**Hoe weet je dat je sensor werkt?**

Je kan in de code een soort debug-elementen inbouwen. Bijvoorbeeld door een led te laten branden bij een bepaalde waarde, maar ook kun je in de Seriële monitor een regel tekst laten verschijnen.

**Beschrijf de technische eigenschappen van deze sensor**

Deze sensor kan het licht meten. De sensor geeft de waarde terug in een getal van 0 - 1024. Waarbij 0 aangeeft dat er enorm veel licht is. De waarde 1024 staat voor geen licht.

**Wat is een alternatief, als je het niet aan de praat krijgt?**

Wanneer het niet lukt om de sensor aan de praat te krijgen kun je op internet zoeken naar oplossingen. Over elke sensor is enorm veel informatie te vinden.

**Code**

    // Code voor Lichtsensor
    
    int sensorPin = A0; // Dit is de pin waar de sensor op zit
    int ledPin = 13; // De pin waar de LED op zit
    int sensorValue = 0; // De standaard waarde van de sensor
     
    void setup () 
    {
      pinMode (ledPin, OUTPUT);
      Serial.begin (9600);
    }
     
    void loop () 
    {
      sensorValue = analogRead (sensorPin);
    
      if(sensorValue > 400) {
        // Dan wordt het donker, dus moet de led aan
        digitalWrite (ledPin, HIGH);
      } else {
        digitalWrite (ledPin, LOW);
      }
      
      Serial.println (sensorValue, DEC);
    }

![Lichtsensor 2](https://www.dropbox.com/s/zwyhw2nk4wsy8lh/Bestand%2001-03-16%2013%2052%2023.jpeg?dl=0)