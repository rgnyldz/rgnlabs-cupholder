# Smart Cupholder

A 3D-printed cupholder that weighs your cup and sends the reading to Home Assistant, so it can track your sips and remind you to drink water.

## Parts

- ESP32-C6 Super Mini
- 1 kg bar load cell (4 wires)
- HX711 amplifier
- Jumper wires and a USB-C cable
- 2x M4 and 2x M5 screws, plus washers if needed
- 3D-printed bottom and top parts

## Wiring

| From | To |
|---|---|
| Load cell Red | HX711 E+ |
| Load cell Black | HX711 E- |
| Load cell White | HX711 A- |
| Load cell Green | HX711 A+ |
| HX711 VCC | ESP32-C6 3V3 |
| HX711 GND | ESP32-C6 GND |
| HX711 DT | ESP32-C6 GPIO20 |
| HX711 SCK | ESP32-C6 GPIO19 |

Load cell wire colors can vary, so check your datasheet. The schematic is at the bottom of this page.

## Setup

1. Print both parts.
2. Screw the load cell between them. The top part must not touch the bottom part.
3. Wire everything as shown above.
4. Flash the ESP32 with ESPHome.
5. Calibrate: note the raw reading when empty and with an object of known weight, then put both values into `calibrate_linear`.
6. Add the device to Home Assistant.
7. Create the two helpers below.
8. Create your reminder automation.

## Home Assistant Helpers

Go to **Settings → Devices & services → Helpers → Create helper**.

| Name | Type | Settings | Entity ID | Purpose |
|---|---|---|---|---|
| Cup last weight | Number | Min 0, Max 2000, Step 1, Unit g | `input_number.cup_last_weight` | Stores the last cup weight |
| Last sip | Date and/or time | Date and time | `input_datetime.last_sip` | Stores when you last drank |

Check that the entity IDs match the ones used in your automation.

## Usage

Place your cup on the holder to see its weight in grams. If the empty reading drifts, remove the cup and press **Tare** in Home Assistant.

## Future Plans (V2)

- Physical Tare button
- LED drink reminder

## Schematic

<img width="2710" height="1915" alt="image" src="https://github.com/user-attachments/assets/88191f83-637d-4420-a9d6-0431dde1a659" />