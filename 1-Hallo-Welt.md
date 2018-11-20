![](https://github.com/schmormeister/arduino/blob/master/halloWelt/Blink_Steckplatine.png)

# Teile Liste
* Arduino
* LED RED

***
# Schaltplan
![](https://github.com/schmormeister/arduino/blob/master/halloWelt/Blink_Schaltplan.png)

***

<pre><code>
// HALLO WELT AUF ARDUINICH
// Auf Pin13 und GND steckt eine LED
// und die Blink 1*pro Sekunde

int led = 13;                   

void setup() { 
  pinMode(led, OUTPUT);     
}

void loop() {                   
  digitalWrite(led, HIGH);      
  delay(1000);                  
  digitalWrite(led, LOW);       
  delay(1000);               
}
</code></pre>