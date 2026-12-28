# <img src="assets/solis-favicon.png" width="28" height="28" alt=""> Solis website

[Solis](https://akitalabsinc.github.io/solis/) is a hydroponics monitoring and automation system from [Akita Labs Inc.](https://akitalabs.ca/). The public site explains [Adaptive AI](https://akitalabsinc.github.io/solis/#adaptive-ai), includes a [setup guide](https://akitalabsinc.github.io/solis/getting-started/), and shows [interface screenshots](https://akitalabsinc.github.io/solis/#screenshots).

GitHub Pages publishes the static HTML, styles and assets from the root of `main`. Preview the site locally with `python -m http.server 8000` from this directory.

## Fleet dashboard and wallboard

The dashboard and wallboard fit 2, 4, 5, 6, 8 or 10 controllers on one screen. In this six-rack example, Propagation reports a low reservoir and a blocked pump. All screenshots use simulated data.

[![Six controllers on the Solis fleet dashboard](assets/solis-fleet-dashboard.webp)](https://akitalabsinc.github.io/solis/#screenshots)

[Wallboard](assets/solis-fleet-wallboard.webp) · [Phone](assets/solis-fleet-mobile.webp) · [Fleet setup](https://akitalabsinc.github.io/solis/getting-started/#fleet)

## Controller views and updates

[Basic dashboard](assets/solis-device-dashboard-basic.webp) · [Advanced dashboard](assets/solis-device-dashboard.webp) · [Sensor history](assets/solis-dashboard-charts.webp) · [Solis OTA Flasher](assets/solis-ota-flasher.webp)

Use the fleet computer to [update one controller over Wi-Fi](https://akitalabsinc.github.io/solis/getting-started/#updates). The controller switches off all relays during the update.

The [Home Assistant setup section](https://akitalabsinc.github.io/solis/getting-started/#home-assistant) covers MQTT discovery and supported Google Assistant and Alexa connections.

For Solis inquiries, contact [info@akitalabs.ca](mailto:info@akitalabs.ca).
