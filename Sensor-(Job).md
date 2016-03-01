Ik heb gekozen om aan de slag te gaan met de PIR bewegingssensor.

![PIR sensor](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/d15fb8/movement-detector-using-the-pir-sensor/Images/sense.jpg)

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

Deze sensor kan beweging detecteren en koppelt dan een digitaal signaal terug. Hierbij heb je dus een on or off signaal. Dit kan je gebruiken voor vervolg stappen om het signaal te gebruiken in het aansturen van bijvoorbeeld een ledje ( aan indien beweging o.i.d. )

**Wat is een alternatief, als je het niet aan de praat krijgt?**

Wanneer het niet lukt om de sensor aan de praat te krijgen kun je op internet zoeken naar oplossingen. Over elke sensor is enorm veel informatie te vinden.


**Code**

    // Code voor PIR Sensor
    
    int ledPin= 13; // Pin waar de LED op zit
    int inputPin= 2; // Pin waar de informatie uit de sensor binnenkomt
    
    void setup(){
      pinMode(ledPin, OUTPUT);
      pinMode(inputPin, INPUT);
      Serial.begin (9600);
    }
    
    void loop(){
      // Variabel om de waarde op te slaan
      int value = digitalRead(inputPin);
    
      // Wanneer de variabel gelijk is aan hoog, dan is er geen beweging
      if (value == HIGH){
          Serial.println ("-UNDETECTED-");
          digitalWrite(ledPin, LOW);
          delay(100);
        } else {
          // Anders is er wel beweging
          Serial.println ("-DETECTED-");
          // Laat lampje branden
          digitalWrite(ledPin, HIGH);
          delay(100);
          digitalWrite(ledPin, LOW);
        } 
      
    }

[Filmpje || werkende PIR sensor](https://www.dropbox.com/s/kl3drnq62hrvb1i/20160301_122734.mp4?dl=0)