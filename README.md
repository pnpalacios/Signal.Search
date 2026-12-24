# Signal.Search 2.0

A Windows viewer for the Excel logs made by the Scan Logger phone app: search, filter, map and compare Wi-Fi, Bluetooth, Bluetooth LE and cell tower sightings.

[![Download Signal.Search for Windows](download.svg)](https://github.com/pnpalacios/Signal.Search/releases/latest/download/Signal.Search.zip)

This download starts **empty**. It has no scans, devices, places or settings in it.

## Start it

1. Press the **Download** button above (not the green *Code* button), right-click `Signal.Search.zip` and choose **Extract All**.
2. Open the `Signal.Search` folder and double-click `Signal.Search.exe`. Nothing needs to be installed.
3. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. The app isn't code-signed.
4. Copy your Scan Logger `.xlsx` files into the `Files` folder, then use **Database & files > Import files**.

Your data stays on your PC, in a `data` folder next to the app. The map and address search need internet.

## Rebuild it

Install Go 1.22 or newer and run `source\build.bat`.

## Included work by others

Leaflet 1.9.4 (map), and a maker list of IEEE address prefixes in Nmap's format.