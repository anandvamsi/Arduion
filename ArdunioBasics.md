## What is Ardunio


## what are the components in Ardunio


## what is 5v and 3.3v
Think of these as electricity supply points.

- 5V → Power a 5V sensor.
- 3.3V → Power a 3.3V sensor.
- GND → Electrical return connection
  
Your Arduino Uno has a pin labelled 5V.
- 5V pin: Supplies 5 volts of electricity.
- GND pin: Means Ground. It provides the return path for electrical current.



First program :- we need need a LED to blink the light
```bash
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

```
