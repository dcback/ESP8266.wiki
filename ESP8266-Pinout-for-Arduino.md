###  NodeMCU Pinout for Arduino

[ESP8266 Pinout for Arduino](https://www.theengineeringprojects.com/wp-content/uploads/2018/10/Introduction-to-NodeMCU-V3-768x541.png)

###  ESP8266 GPIO pin numbers
* static const uint8_t D0   = 16;
* static const uint8_t D1   = 5;     // I2C Bus SCL (clock) 
* static const uint8_t D2   = 4;     // I2C Bus SDA (data)
* static const uint8_t D3   = 0;   
* static const uint8_t D4   = 2;     // Same as "LED_BUILTIN", but inverted logic
* static const uint8_t D5   = 14;    // SPI Bus SCK (clock)
* static const uint8_t D6   = 12;    // SPI Bus MISO
* static const uint8_t D7   = 13;    // SPI Bus MOSI
* static const uint8_t D8   = 15;    // SPI Bus SS (CS)
* static const uint8_t D9   = 3;     // RX0 (Serial console)
* static const uint8_t D10  = 1;     // TX0 (Serial console)