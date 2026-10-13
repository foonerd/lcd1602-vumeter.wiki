# Wiring

Every supported module hangs on I2C: four wires. The Waveshare LCD1602 I2C and RGB modules bring a PH2.0 four-pin lead; a backpack module has a four-pin header.

## The default: the hardware bus

```mermaid
flowchart LR
    subgraph Pi["Raspberry Pi 40-pin header"]
        P1["pin 1 · 3V3"]
        P3["pin 3 · GPIO 2 · SDA1"]
        P5["pin 5 · GPIO 3 · SCL1"]
        P6["pin 6 · GND"]
    end
    subgraph LCD["LCD1602 module"]
        VCC
        SDA
        SCL
        GND
    end
    P1 --- VCC
    P3 --- SDA
    P5 --- SCL
    P6 --- GND
```

| Module pin | Raspberry Pi | BCM | Header pin |
| --- | --- | --- | --- |
| VCC | 3.3 V (or 5 V, pin 2 or 4, where the module takes it) | | 1 |
| GND | GND | | 6 |
| SDA | SDA1 | GPIO 2 | 3 |
| SCL | SCL1 | GPIO 3 | 5 |

The Waveshare modules run at 3.3 V or 5 V and hold their own pull-ups; a bare PCF8574 backpack module wants 5 V for a readable contrast, and its I2C lines then sit at 5 V through the backpack's pull-ups. The Pi's SDA1 and SCL1 have 1.8 kΩ pull-ups to 3.3 V on the board; a 5 V backpack is common practice on the Pi and the Waveshare wiki shows it, but the strictly correct wiring for a 5 V module is a level shifter on SDA and SCL.

Volumio's own boot configuration enables this bus (`dtparam=i2c_arm=on`); nothing to write.

## The other buses

The connection section of the settings page offers two more, each written to `/boot/userconfig.txt` between the plugin's marks when you save, and asking for a restart:

| Setting | Lines written | Pins |
| --- | --- | --- |
| Hardware bus 0 | `dtparam=i2c_vc=on` | GPIO 0 (SDA0, pin 27), GPIO 1 (SCL0, pin 28). The HAT EEPROM bus; free when no HAT uses it. |
| Software bus on chosen pins | `dtoverlay=i2c-gpio,bus=3,i2c_gpio_sda=23,i2c_gpio_scl=24,i2c_gpio_delay_us=2` | Any two GPIOs, by BCM number. Slower than a hardware bus; 10 to 15 frames a second suit it. |

The plugin removes its lines when it is uninstalled.

## Module variants

| Module | Controller | I2C addresses | Backlight |
| --- | --- | --- | --- |
| Waveshare LCD1602 RGB Module | AiP31068L | 0x3E, RGB at 0x60 (PCA9633) | RGB |
| Waveshare LCD1602 I2C Module | AiP31068L | 0x3E | Fixed, always on |
| Grove LCD RGB Backlight v4 | JHD1313 (AiP31068 compatible) | 0x3E, RGB at 0x62 | RGB |
| Grove LCD RGB Backlight v5 | AiP31068 | 0x3E, RGB at 0x30 | RGB |
| DFRobot Gravity RGB LCD1602 | AiP31068 | 0x3E, RGB at 0x60, 0x6B or 0x2D by revision | RGB |
| A 1602 on a PCF8574 backpack | HD44780 behind the expander | 0x27 (PCF8574) or 0x3F (PCF8574A); 0x20 to 0x27 and 0x38 to 0x3F by jumpers | On or off, through the backpack's pin |
| Winstar WEH001602 OLED on a backpack | WS0010 behind the expander | as the backpack | None (OLED) |
| Winstar WEO/WEA, Newhaven NHD-0216CW OLED | US2066 | 0x3C or 0x3D | None (OLED) |
| Midas MCCOG21605, Newhaven NHD-C0216CiZ | ST7032i | 0x3E | Fixed |

The [[Displays]] page says how the plugin tells them apart and which it has to be told.

## A PC

On an x86 player the plugin works with a USB I2C adapter that gives a `/dev/i2c-N` (a CH341A board, for one). Set the bus number on the settings page to the adapter's; no boot configuration is written on a PC.
