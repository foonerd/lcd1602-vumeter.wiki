# Quick Start

Four wires, one zip, a restart.

## 1. Wire the display

Power the module from the Pi's 3.3 V or 5 V pin (the Waveshare modules take either), GND to GND, SDA to GPIO 2 (header pin 3), SCL to GPIO 3 (header pin 5). The [[Wiring]] page has the diagram and the other buses.

## 2. Install the plugin

Download the zip from the [releases](https://github.com/foonerd/lcd1602-vumeter/releases) and install it from Volumio's Plugins page (the Upload button), then turn it on. The installer checks the I2C bus, the `i2c` group and the `i2c-dev` module, writes the display service and a sudo rule for the plugin, and asks for a restart where the boot configuration changed.

<p align="center"><img src="images/boot.svg" width="420" alt="Volumio / booting..."> <img src="images/ready.svg" width="420" alt="Volumio / ready"></p>

## 3. Restart once

The audio tap joins the player's output chain when Volumio builds it at start, so the first start after the install shows the player's state but no levels; the plugin says so and offers the restart. After it, play something: the bars move.

<p align="center"><img src="images/bars-blocks.svg" width="520" alt="The bars"></p>

## 4. Look at the settings

The plugin's page under Plugins, Installed has five sections: the [connection](Settings#connection), the [meter](Settings#meter), the [standby](Settings#standby) screen, the [messages](Settings#messages) and the [RGB backlight](Settings#rgb-backlight). The defaults suit a Waveshare module on the hardware bus; Detect on the connection section names what answers on the bus, Test puts a pattern on the glass.

## When nothing shows

[[Troubleshooting]] goes through it: the bus, the address, the backpack's pin layout, the tap in the chain.
