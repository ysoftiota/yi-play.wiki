| Pin | Arduino Zero Board Pin | CPU PIN | IOTA Play pin function | Power domain | Notes |
|---|---|---|---|---|---|
|| **Digital Low Pins** |
| 0 | 0 -> RX | PA11 | 0 -> RX | 3.3V/5V switchable |
| 1 | 1 <- TX | PA10 | 1 <- TX | 3.3V/5V switchable |
| 2 | 2 | PA14 | ACCELEROMETER INTERRUPT | 3.3V/5V switchable | To be able to use this pin as I/O desolder R45, R42 |
| 3 | ~3 | PA09 | RADIO INTERRUPT | 3.3V/5V switchable | To be able to use this pin as I/O desolder R59 |
| 4 | ~4 | PA08 | RADIO RESET | 3.3V/5V switchable | To be able to use this pin as I/O desolder R57 |
| 5 | ~5 | PA15 | ~5 | 3.3V/5V switchable |
| 6 | ~6 | PA20 | ~6 | 3.3V/5V switchable |
| 7 | 7 | PA21 | 7 | 3.3V/5V switchable |
|| **Digital High Pins** |
| 8 | ~8 | PA06 | RADIO_NSS | 3.3V/5V switchable | To be able to use this pin as I/O desolder R58 |
| 9 | ~9 | PA07 | ~9 | 3.3V/5V switchable |
| 10 | ~10 | PA18 | ~10 | 3.3V/5V switchable |
| 11 | ~11 | PA16 | ~11 | 3.3V/5V switchable |
| 12 | ~12 | PA19 | ~12 | 3.3V/5V switchable |
| 13 | ~13 / LED | PA17 | ~13 | 3.3V/5V switchable |
|| **Analog Connector** |
| 14 | A0 | PA02 | A0 | 3.3V only | 
| 15 | A1 | PB08 | A1 | 3.3V only |
| 16 | A2 | PB09 | A2 | 3.3V only |
| 17 | A3 | PA04 | A3 | 3.3V only |
| 18 | A4 | PA05 | A4 | 3.3V only |
| 19 | A5 | PB02 | A5 | 3.3V only |
|| **I2C** |
| 20 | SDA | PA22 | SDA | 3.3V/5V switchable |
| 21 | SCL | PA23 | SCL | 3.3V/5V switchable |
|| **SPI (Legacy ICSP)** |
| 22 | 1 / MISO | PA12 | RADIO_MISO | 3.3V only | To be able to use this pin as I/O desolder R61\. Can be shared with other SPI peripherals using different CS. |
|    | 2 / 5V0 |
| 23 | 3 / MOSI | PB10 | RADIO_MOSI | 3.3V only | To be able to use this pin as I/O desolder R60\. Can be shared with other SPI peripherals using different CS. |
| 24 | 4 / SCK | PB11 | RADIO_SCK | 3.3V only | To be able to use this pin as I/O desolder R62\. Can be shared with other SPI peripherals using different CS. |
|    | 5 / RESET |
|    | 6 / GND |
|| **LEDs** |
| 25 | |PB03 | LED D7 | 3.3V only |
| 26 | |PA27 | LED D6 | 3.3V only |
|| **USB** |
| 27 | USB_HOST_ENABLE | PA28 | USB_HOST_ENABLE | 3.3V only |
| 28 | USB_NEGATIVE | PA24 | USB_NEGATIVE | 3.3V only |
| 29 | USB_POSITIVE | PA25 | USB_POSITIVE | 3.3V only |
|| **Other** |
| 30 | EDBG_UART TX | PB22 | BUTTON SW3 | 3.3V only |
| 31 | EDBG_UART RX | PB23 | BUTTON SW5 | 3.3V only |
| 32 | EDBG_SDA | PA22 | PIN 20 | N/A |
| 33 | EDBG_SCL | PA23 | PIN 21 | N/A |
| 34 | EDBG_MISO | PA19 | PIN 12 | N/A |
| 35 | EDBG_MOSI | PA16 | PIN 11 | N/A |
| 36 | EDBG_SS | PA18 | PIN 10 | N/A |
| 37 | EDBG_SCK | PA17 | PIN 13 | N/A |
| 38 | EDBG_GPIO0 | PA13 | SUBSYSTEM POWER ENABLE | 3.3V only |
| 39 | EDBG_GPIO1 | PA21 | PIN 7 | N/A |
| 40 | EDBG_GPIO2 | PA06 | PIN 8 | N/A |
| 41 | EDBG_GPIO3 | PA07 | PIN 9 | N/A |
| 42 | AREF | PA02 | AREF | 3.3V only |
| 43 | DAC output A0 | PA02 | DAC output A0 | 3.3V only |