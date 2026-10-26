# Settings

The page follows the player's language (Settings, Appearance) in English, German, French, Italian, Dutch, Spanish, Polish, Japanese and Chinese; any other language shows English. The glass itself is not translated: the message texts are yours to write, 16 characters a row, and the HD44780 character set has no accented letters, so keep them to plain ASCII.

The plugin's page under Plugins, Installed, LCD1602 VU Meter. Five sections, each with its own Save. A save reaches the running display within two seconds; only a change of bus, controller or address opens the display anew, and only a change of bus writes the boot configuration and asks for a restart.

## Connection

| Setting | Values | What it does |
| --- | --- | --- |
| I2C bus | Hardware bus 1 (GPIO 2/3) · Hardware bus 0 (GPIO 0/1) · Software bus on chosen pins | Which bus the display hangs on. Bus 1 is enabled by Volumio; the other two are written to `/boot/userconfig.txt` on save, see [[Wiring]]. |
| SDA GPIO, SCL GPIO | 0 to 27 | The software bus's pins, by BCM number. |
| Display controller | Automatic · AiP31068 · ST7032 · US2066 OLED · HD44780 on a PCF8574 backpack · Winstar WS0010 OLED on a backpack | See [[Displays]]. Automatic finds everything but an ST7032 and a WS0010. |
| Display address | Automatic, or one of 0x3E, 0x3C, 0x3D, 0x27, 0x3F and the jumpered backpack addresses | |
| Backpack pins | Standard · Alternate | Backpacks only; garbled text means the other one. |
| Contrast | 0 to 63 | ST7032 only; about 40 at 3.3 V. |
| RGB backlight driver | Automatic · None · 0x60 · 0x62 · 0x2D · 0x6B · 0x30 | See [[Displays]]. |
| Detect | button | Scans the bus with `i2cdetect` and names what answers. |
| Test display | button | A test pattern for four seconds. |

## Meter

<p align="center"><img src="images/bars-blocks.svg" width="420" alt="Blocks"> <img src="images/bars-lines.svg" width="420" alt="Lines"><br><img src="images/bars-segments.svg" width="420" alt="Segments"> <img src="images/bars-needle.svg" width="420" alt="Needle"></p>

| Setting | Values | What it does |
| --- | --- | --- |
| Gain | -12 to +12 dB | Added to the measured level before it is drawn. |
| Measurement | RMS (VU) · Peak | RMS is loudness as a VU meter shows it, with a 40 ms attack and a 300 ms release; peak follows every transient. |
| Range | 20 to 60 dB | How many decibels the bar spans below full scale. |
| Bar style | Blocks · Lines · Segments · Needle | Blocks: a solid bar, five steps a cell (75 across). Lines: three thin lines a cell. Segments: two broad segments a cell. Needle: one line at the level. |
| Peak hold | on/off, 100 to 5000 ms | A marker at the highest level, held, then falling at 40 dB/s. |
| L and R labels | on/off | A letter before each bar; off, the bars take all sixteen cells. |
| Frames per second | 5 to 30 | How often the glass is redrawn; only the cells that changed are written. |

<p align="center"><img src="images/bars-no-labels.svg" width="420" alt="Without labels"></p>

## Standby

What the display shows while nothing plays.

<p align="center"><img src="images/idle-clock-date.svg" width="420" alt="Clock and date"> <img src="images/idle-text-clock.svg" width="420" alt="Text and clock"><br><img src="images/idle-big-clock.svg" width="420" alt="Large clock"> <img src="images/idle-big-clock-12h.svg" width="420" alt="Large clock, twelve hours"></p>

| Setting | Values | What it does |
| --- | --- | --- |
| Pause goes to standby | on | Volumio's play button pauses rather than stops, so a paused player is the usual resting state. On, a pause is treated as a stop after the seconds below: the standby rows and the standby colour, then the backlight off after the seconds at the end of this table, all counted from the pause. Off, the pause message (or the still bars, with the messages off) stays until the player stops or plays. |
| Standby after a pause | 0 (at once) to 3600 s | 0 shows standby the moment the player pauses; a few seconds show the *Paused* message first. Playing again brings the bars back at once. |
| Layout | Two rows · Large clock | Two rows, each chosen below, or the time in large digits across both rows. |
| First row, Second row | Text · Clock · Date · Blank | |
| Text | up to 16 characters a row, rows separated by `\|` | For rows set to Text. |
| Clock format | 20:45 · 20:45:07 · 08:45 PM · 8:45 PM · 08:45:07 PM | For clock rows and the large clock; a twelve-hour format puts AM or PM beside the large digits. |
| Date format | Tue 13 Oct · Tuesday 13 October · Tue 13 Oct 2026 · 13.10.2026 · 13/10/2026 · 10/13/2026 · 2026-10-13 · Tue 13.10. · Tuesday | In the player's language where the format names the day or month. |
| Backlight off after | 0 (never) to 86400 s | Seconds of standby after which the backlight goes dark; music brings it back. |

## Messages

What the display says at the player's moments. Two rows each, separated by `|`, 16 characters a row.

<p align="center"><img src="images/boot.svg" width="420" alt="Booting"> <img src="images/ready.svg" width="420" alt="Ready"><br><img src="images/pause.svg" width="420" alt="Paused"> <img src="images/shutdown.svg" width="420" alt="Shutting down"><br><img src="images/reboot.svg" width="420" alt="Restarting"> <img src="images/no-tap.svg" width="420" alt="No audio tap"></p>

| Setting | Default | When |
| --- | --- | --- |
| Show messages | on | Off: standby while booting, the bars while paused, a cleared glass when the system goes down. |
| Booting | `Volumio\|booting...` | From the display service's start, before Volumio is up, until the plugin says ready. |
| Ready | `Volumio\|ready` | For two and a half seconds once the plugin has started. |
| Paused | `Paused\|waiting on music` | While the player is paused, with the pause mark, for the seconds set under [Standby](#standby) (none by default: standby comes at once). |
| Shutting down | `Volumio\|shutting down` | When Volumio shuts the player down, and when the system is powered off any other way; stays on the glass until the power goes. |
| Restarting | `Volumio\|restarting` | When Volumio or the system restarts. |

"Playing / no audio tap" is not a setting: it shows when the player has been playing for ten seconds and the tap has not published a level, which means the player's output chain was built without it; a restart puts the tap in.

## RGB backlight

For modules with an RGB driver. A module with a plain backlight treats any colour but black as on.

<p align="center"><img src="images/bars-blocks-rgb.svg" width="420" alt="RGB module, white"> <img src="images/pause-rgb.svg" width="420" alt="RGB module, paused"></p>

| Setting | Values | What it does |
| --- | --- | --- |
| Colour while playing | Fixed colour · Follows the level · Off | Level: green through amber to red with the louder channel. |
| Playing, Paused, Standby | `RRGGBB` | The colour in each state; the fixed playing colour when Fixed is chosen. |
| Brightness | 0 to 100 % | Scales every colour. |
