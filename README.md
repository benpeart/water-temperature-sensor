# IOT water temperature sensor

This is a relatively simple IOT sensor I put together to monitor the temperature of the water
coming from my outdoor wood boiler. The temperature probe is read every 5 seconds and a filtered value
is sent to my Home Assistant server via ESPHome about every 25 seconds.

## Home Assistant

Home Assistant has actions that notify me when the water exceeds 185 degrees and is at risk
of boiling over. This typically means I have left a door open and the fire is raging! I have
a second action when the water temperature goes under 150 which typically means I need to load
more firewood. Both wait for the condition to last 5 minutes so a single bad reading can't trigger
them. See `home-assistant-over-temp-action.yaml` and `home-assistant-under-temp-action.yaml`.

A third action, `home-assistant-stale-data-action.yaml`, notifies me if the temperature has not been
updated for 10 minutes. Without it, a sensor that quits reporting would silently disable the other two
alerts. The message says whether the device is offline (power or Wi-Fi) or online but sending no
valid readings (thermocouple wiring), so I know where to start looking.

## Filtering the noisy readings

The MAX31855 and K-Type temperature sensor produce noisy readings: short spikes, brief drops, and
very low readings that can last from minutes to well over an hour. A big median window only helps
with the short ones, adds a lot of delay (15 to 30 minutes) to the real temperature, and lets the long
ones through. The filter in `esphome-wood-boiler.yaml` works in four steps, using the fact that the
water temperature changes slowly (a swing of about 14 C over an hour, and it cools no faster than
about 0.1 C per minute):

1. Drop fault readings (NaN) and impossible values.
2. Take the median of each batch of 5 readings (25 seconds) to remove short spikes and drops.
3. Accept a value only if it is close to the last accepted one: 2 C plus 0.15 C for every minute
   going down, or 1 C for every minute going up. The allowance stops growing after 2 hours, so a long
   glitch can't wear the filter down. While values are being rejected, the last good value keeps
   being published for 60 minutes so nothing looks broken, then publishing stops and the stale-data
   alert tells me the sensor needs attention. A value *above* the last good one is accepted after
   10 minutes, so a bad starting value can't lock the sensor out.
4. Smooth over the last 4 values.

I tested the filter in a simulation (a 15 C sawtooth like the real boiler plus 0 to 55 C glitches lasting
10 minutes to 8 hours). Glitches below about 45 C / 113 F never reached Home Assistant for up to 2 hours,
and those below about 30 C / 86 F were blocked for 8 hours (publishing stops after 60 minutes, which
triggers the stale-data alert). Real heating and cooling were followed to within about 0.5 C. Glitches
that are only a little low (within about 15 C of the real value) can't be told apart from a boiler that
is cooling, so they are only suppressed for roughly 50 minutes.

Everything is tunable with the `substitutions` at the top of the file. To tune it from real data, the
device also publishes the unfiltered reading (every 30 seconds) as **Temperature (raw)**, a
**Rejected readings** counter, and a **Holding last reading** indicator. Plot the raw entity next to the
filtered one to see exactly what the glitches look like.

## Diagnostics

The device also exposes Wi-Fi signal, uptime, IP address, connected SSID, free heap, the reason for
the last reset, and a restart button to Home Assistant, all as diagnostic entities. The signal and the
reset reason are the first things I check when the stale-data alert fires.

## Wiring Diagram

The wiring diagram is pretty simple. I found I had to use a 10k Ohm pull down resistor on the
Chip Select (CS) line or it wouldn't boot or flash reliably:

![Wiring Diagram](water-temperature-sensor.png)

## 3D Printed Project Box

I also included the OpenSCAD file I used to 3D print a case to hold it all:

![Project Box](project-box.png)

## Parts List

Here are the parts I used to build the solution:

[WeMos D1 Mini clone](https://smile.amazon.com/gp/product/B08C7FYM5T/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

[Adafruit MAX31855 breakout board](https://smile.amazon.com/gp/product/B00SK8NDAI/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

[ElectroCookie Solderable Breadboard](https://smile.amazon.com/gp/product/B07ZV8FWM4/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1)

[K-Type Pipe Thread Temperature Sensor Probe](https://smile.amazon.com/gp/product/B07QP6P3NL/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1)

[Stainless Steel Reducer](https://smile.amazon.com/gp/product/B07NZ9XQ19/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)