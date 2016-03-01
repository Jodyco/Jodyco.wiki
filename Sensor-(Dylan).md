Ik heb gekozen om aan de slag te gaan met de IR sensor.


![IRsensor](http://sandhyapower.in/wp-content/uploads/2013/09/ir-sensor-for-tv.jpg)

**Wat heb je nodig om de sensor te laten werken?**

Om de sensor te laten werken heb je nodig:

* Arduino
* Any IR remote
* IR receiver
* Breadboard
* Jumper Cables
* LED 

**Hoe weet je dat je sensor werkt?**

Doordat hij waarde doorgeeft in het scherm en om dit te bevestigen hebben we een LED laten branden. 

**Beschrijf de technische eigenschappen van deze sensor**

Het opvangen van en reageren op infrarood licht. De reactie kan zijn het aansturen van een LED lichtje of bijvoorbeeld een televisie. 

**Wat is een alternatief, als je het niet aan de praat krijgt?**

Mocht het niet lukken om de ir sensor aan de praat te krijgen, kun je op het internet kijken of er een alternatieve code is die eventueel wel werkt. Er is meer dan genoeg te vinden over deze sensor.

    // We need to use the 'raw' pin reading methods
    // because timing is very important here and the digitalRead()
    // procedure is slower!
    //uint8_t IRpin = 2;
    // Digital pin #2 is the same as Pin D2 see
    // http://arduino.cc/en/Hacking/PinMapping168 for the 'raw' pin mapping
    #define IRpin_PIN PIND
    #define IRpin 2
    // for MEGA use these!
    //#define IRpin_PIN PINE
    //#define IRpin 4
     
    // the maximum pulse we'll listen for - 65 milliseconds is a long time
    #define MAXPULSE 65000
     
    // what our timing resolution should be, larger is better
    // as its more 'precise' - but too large and you wont get
    // accurate timing
    #define RESOLUTION 10
     
    // we will store up to 100 pulse pairs (this is -a lot-)
    uint16_t pulses[100][2]; // pair is high and low pulse
    uint8_t currentpulse = 0; // index for pulses we're storing
    
    int ledPin = 13;
    
    void setup(void) {
      Serial.begin(9600);
      Serial.println("Ready to decode IR!");
      pinMode(ledPin, OUTPUT);
    }
     
    void loop(void) {
      uint16_t highpulse, lowpulse; // temporary storage timing
      highpulse = lowpulse = 0; // start out with no pulse length
      
      
    // while (digitalRead(IRpin)) { // this is too slow!
        while (IRpin_PIN & (1 << IRpin)) {
         // pin is still HIGH
     
         // count off another few microseconds
         highpulse++;
         delayMicroseconds(RESOLUTION);
     
         // If the pulse is too long, we 'timed out' - either nothing
         // was received or the code is finished, so print what
         // we've grabbed so far, and then reset
         if ((highpulse >= MAXPULSE) && (currentpulse != 0)) {
           printpulses();
           currentpulse=0;
           return;
         }
      }
      // we didn't time out so lets stash the reading
      pulses[currentpulse][0] = highpulse;
      
      // same as above
      while (! (IRpin_PIN & _BV(IRpin))) {
          digitalWrite(ledPin, HIGH);
    
         // pin is still LOW
         lowpulse++;
         delayMicroseconds(RESOLUTION);
         if ((lowpulse >= MAXPULSE) && (currentpulse != 0)) {
           printpulses();
           currentpulse=0;
           return;
         }
      }
      pulses[currentpulse][1] = lowpulse;
     
      // we read one high-low pulse successfully, continue!
      currentpulse++;
    }
     
    void printpulses(void) {
      Serial.println("\n\r\n\rReceived: \n\rOFF \tON");
    
        digitalWrite(ledPin, LOW);
    
    }
 
[FILMPJE](https://www.dropbox.com/s/qfnjn1c80kscd9n/20160301_150056.mp4?dl=0)