# RC Bait Boat Tracker

A live GPS map for my DIY RC carp baiting airboat. An old Android phone sits inside the hull sending telemetry over 4G to Firebase, and I watch the boat on a GitHub Pages satellite map while driving it from shore with an old crystal radio.

<img src="images/boat.jpg" alt="DIY RC Carp Baiting Airboat" width="380" />

## What carp baiting is

When fishing for carp, you want to drop corn or groundbait in the exact same small spot over and over so fish stay in one feeding area. Usually that spot is 100+ meters offshore, way too far to cast accurately or judge distance by eye. Commercial GPS bait boats cost a lot, so I built my own with spare RC parts.

## Picking the spot

Before driving the boat out, I read up on carp behavior and how bigger fish tend to hold in deeper channels and drop offs rather than shallow flats. I dug up an old bathymetric map of Lago San Roque, lined it up with the house I stayed at on vacation, and picked out the deepest reachable spots from shore to bait consistently.

<img src="images/lago-san-roque-bathymetry.jpg" alt="Lago San Roque 1987 bathymetric map (CIHRSA / INA)" width="340" />

## The boat and radio

It is a simple RC airboat so there is no underwater prop to get caught on weeds or fishing lines.

* 1 brushless motor for propulsion
* 2 servos: one moves a piece of cardboard as the rudder, the other releases the bait
* Vintage Futaba Conquest FP-T6NFK FM radio with crystals (no built in telemetry)
* An old Android phone inside the boat for GPS and 4G

<img src="images/futaba-radio.png" alt="Futaba Conquest FP-T6NFK FM Radio" width="340" />

## Why an old Android phone

At first I looked into using an ESP32 with a GPS module, compass, and 4G SIM board. Adding all those parts up got expensive fast, plus I would have had to wire and power everything myself. An old Android phone already has GPS, compass, 4G, and a battery built in for way less money, so I just put a SIM card in one and threw it in the boat.

## Android app and live map

I made a small Android app for the boat phone that reads GPS coordinates, heading, and speed and pushes them over 4G to Firebase Realtime Database (`boat_data`).

<img src="images/android-app-1.png" alt="Android Telemetry App Splash Screen" width="250" /> <img src="images/android-app-2.png" alt="Android Telemetry App Live Data" width="250" />

On shore I open `index.html` hosted on GitHub Pages. It shows the boat moving on a Leaflet satellite map and draws a 4 meter target circle over the baiting spot. Once the boat enters the circle, it plays a sonar beep 5 times so I do not have to look down while holding the Futaba and know right when to drop the bait.

<img src="images/live-map.png" alt="Live Map Tracking to the Spot" width="320" />

## Results

It worked. I caught my personal record carp with it at 3.17 kg.

<img src="images/carp.png" alt="3.17 kg Carp" width="340" />

## Config

This repo is mostly just to show off the build, though anyone is free to copy the map code. Copy `config.example.js` to `config.js`, fill in your Firebase keys and target coordinates, and serve the folder over HTTP.
