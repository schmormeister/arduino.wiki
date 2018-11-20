[Zum Projekt Blinki mit Taster](https://github.com/schmormeister/arduino/blob/master/blinkimitSchalter)
![blinkimittaster](https://github.com/schmormeister/arduino/blob/master/blinkimitSchalter/blinkiMitTaster_Steckplatine.png)

***
## Teileliste
* Arduino UNO
* R10K Ohm
* Taster
* LED

***
![blinkimittaster](https://github.com/schmormeister/arduino/blob/master/blinkimitSchalter/blinkiMitTaster_Schaltplan.png)

***
<pre><code>
//LED soll leuchten mit Schalter
//delay(10) eine kleine Pause um den Tastenprell zu minimieren

const int LED = 13;
const int BUTTON = 7;
int val = 0;

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(BUTTON, INPUT);

}

void loop() {
  val = digitalRead(BUTTON);
  if(val==HIGH){
    digitalWrite(LED, HIGH);
    delay(10);
  } else {
    digitalWrite(LED, LOW);
    delay(10);
  }
}
</code></pre>