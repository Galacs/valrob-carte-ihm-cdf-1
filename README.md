# Carte IHM CDF 1

*2025-11-24 - 2025-12-18*

ESP32-S3-WROOM-1 HM interface card

## IC List

- ESP32-S3-WROOM-1 (Main MCU Module)
- TLV757P (MCU 3v3 LDO)
- SSD1315 (128x64 OLED display)
- 3x WS2812B (RGB status leds)
- 74HC14 (HEX Schmitt trigger)

## Related repositories

- [Valrobotik/ihm-fw-2026](https://github.com/Valrobotik/ihm-fw-2026) (firmware for this board)
- [Galacs/valrob-carte-actionneurs-cdf-1](https://github.com/Galacs/valrob-carte-actionneurs-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-alim-cdf-1](https://github.com/Galacs/valrob-carte-alim-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-moteur-cdf-1](https://github.com/Galacs/valrob-carte-moteur-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-pami-cdf-1](https://github.com/Galacs/valrob-pami-cdf-1) (related 2026 CDF board)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pin definitions

```c
#define DIP_A_PIN 14
#define DIP_B_PIN 21
#define DIP_C_PIN 47
#define DIP_D_PIN 48

#define STARTER_PIN 11

#define TEAM_A_PIN 13
#define TEAM_B_PIN 12

#define UP_BTN_PIN 10
#define DOWN_BTN_PIN 17
#define CONF_BTN_PIN 18

#define OLED_I2C_SCL 3
#define OLED_I2C_SDA 9

#define RBG_LEDS_PIN 45

#define BATT_SENSE_PIN 2
```
