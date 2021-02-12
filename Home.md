Welcome to the AVRCompiler documentation!

You can find here all the basics functions and porperties of microcontroller C.

# Basic Blink Example

this example was build for atmega328p
```C
#ifndef F_CPU
#define F_CPU 1600000UL
#endif

#include <avr/io.h>
#include <util/delay.h>

int main(void) {
    DDRC |= (1 << PC5);
    while (1) {
        PORTC ^= (1 << PC5);
        _delay_ms(500);
    }
    return 0;
}
```
