# Troubleshooting

In order of likelihood. The display service's lines are in the journal: `sudo journalctl -u lcd1602-vumeter -b`, prefixed `lcd1602-vumeter:`.

## Nothing on the glass, no backlight

Power. VCC and GND first; see [[Wiring]] for the pin.

## The backlight is on, the glass is blank or flickers

Supply first: a module fed 3.3 V that wants 5 V (every backpack, every integrated module without a contrast trimmer, the Freenove 1602IIC among them) lights its backlight and shows nothing, or a flicker, however correct the writes; move VCC to a 5 V pin. Only the Waveshare modules, and others whose sheet says so, run at 3.3 V.

With the supply right, the daemon may not be reaching the controller. Press Detect on the connection section, or on the player:

```sh
sudo i2cdetect -y 1
```

| What it shows | What it means |
| --- | --- |
| Nothing at all | SDA and SCL swapped, or on the wrong pins, or the bus is not the one set. `ls /dev/i2c-*` lists the buses the kernel has. |
| `3e` | An AiP31068 or ST7032 module. Automatic takes it for an AiP31068; an ST7032 has to be chosen. |
| `27` or `3f` | A backpack, or an integrated module like the Freenove 1602IIC. Found automatically. If the glass stays blank at 5 V, turn the contrast trimmer on the back, where there is one. |
| `3c` or `3d` | A US2066 OLED. Found automatically. |
| Another address | A backpack with its address jumpers set: choose the address on the settings page. |

The journal says what the daemon found: `display: aip31068 on i2c-1 0x3E (native); backlight pca9633 at i2c-1 0x60`, or `no display: ... ; trying again every 5s`.

## Garbled characters

On a backpack: the other pin layout (Backpack pins, Alternate). On an ST7032 brought up as an AiP31068: choose ST7032. A software bus too fast for its wiring: a longer `i2c_gpio_delay_us` in `/boot/userconfig.txt`, or fewer frames a second.

## The bars do not move

The display shows "Playing / no audio tap" after ten seconds, or the bars sit at the bottom while music plays. The tap is not in the player's output chain. Volumio builds the chain at start from every enabled plugin's contribution, so the first start after the install needs a restart; the plugin asks for it. To look:

```sh
grep -c "LCD1602 VU meter section" /etc/asound.conf   # 1 when the tap is in the chain
ls /dev/shm/vutap.*                                   # the ring, while music plays
```

A ring that exists while the bars stand still is a daemon problem: `sudo journalctl -u lcd1602-vumeter -b`.

## The bars move but the sound is not measured where expected

The tap measures the stream the player hands to the output chain, before Volumio's software volume where that is in use, so the bars follow the recording's level, not the volume knob. With a hardware mixer there is no difference.

## Paused shows the bars, or standby shows nothing

Show messages is off (Messages section). On, the pause rows and the lifecycle messages show; off, the bars stay through a pause and the boot shows standby.

## The boot message never gives way

The plugin is installed but turned off: the service still runs and waits ninety seconds for the plugin, then shows standby. Turn the plugin on, or uninstall it to remove the service.

## The clock is wrong

The daemon reads the player's time zone at start; a time zone changed in Volumio's settings is read at the next start of the service (`sudo systemctl restart lcd1602-vumeter`) or at the next boot.

## Installing a newer version

`volumio plugin install` refuses a plugin that is installed already ("Plugin lcd1602_vumeter already exists"). A newer zip goes in with `volumio plugin update`, from a fresh folder as the install did, the zip outside it:

```sh
mkdir lcd1602_vumeter && cd lcd1602_vumeter
miniunzip ../lcd1602_vumeter-<version>.zip
volumio plugin update
```

It replaces the plugin's folder, runs the installer again and keeps the settings; the running plugin and display service go on with the old version until the player restarts, so restart it afterwards. Once the plugin is in the store, updates come through the Plugins page.

## Command line

The daemon answers on the player as the `volumio` user:

```sh
/data/plugins/system_hardware/lcd1602_vumeter/scripts/run.sh --probe        # the bus, and the display it would open
/data/plugins/system_hardware/lcd1602_vumeter/scripts/run.sh --ping         # how the running daemon is
/data/plugins/system_hardware/lcd1602_vumeter/scripts/run.sh --say 'Hello|there'
/data/plugins/system_hardware/lcd1602_vumeter/scripts/run.sh --test
```
