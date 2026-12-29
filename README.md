# Tally Buddy

**Wireless tally lights for every camera.**

Tally Buddy provides a simple and affordable solution for broadcast tally lights. Every light connects wirelessly and shows up on one dashboard, so you can easily see and manage all of them. Short a light? Any phone or tablet can fill in.

> **Early version.** The L1 light is being built now. The dashboard and phone tally are working and in testing. There's nothing to download yet. Treat it as a backup, not your only tally.

<p>
<img src="images/teaser-light.png" width="32%" alt="Illustration of a Tally Buddy Light glowing red on an operator's monitor">
<img src="images/teaser-dashboard.png" width="32%" alt="The dashboard on a laptop, with a message on an operator's phone">
<img src="images/teaser-phone.png" width="32%" alt="Two phones used as tally lights, one red for program and one green for preview">
</p>

## Tally Buddy Light L1

A tally light about 2 inches square that sits on the operator's monitor. It's red when they're live and green when they're next.

- **Truly wireless.** It runs on its own battery and charges over USB-C.
- **Standard mount.** A 1/4"-20 thread fits the arms and mounts you already have.
- **Easy to see, easy on the eyes.** The whole face glows evenly, and you set the brightness.
- **Managed from one place.** Check battery and Wi-Fi signal, or change a light's camera number, without walking to the camera.
- **No base station for the lights.** They connect over the Wi-Fi you already have.

This is what the L1 is designed to do. It's in the works, and the picture above is an illustration.

## One dashboard for the whole show

Open it on a laptop at the tech table to see every camera at once, up to 8.

![Overview with eight cameras, one on program, one on preview and one asking for help](images/overview.png)

Send a quick message, or type your own, to one camera or all of them.

![Messages page with quick messages such as Tighter, Wider and Check focus](images/messages.png)

Every light is here with its battery, Wi-Fi signal and connection. Change its camera number from this page too.

![Lights page with two Lights](images/lights.png)

The names and addresses in these pictures are made up.

## Phones fill the gaps

Extra camera, or a light that needs charging? Open `tallybuddy.local` in any phone's browser and pick a camera. There's no app to install. The whole screen turns red on program and green on preview.

<p>
<img src="images/program.png" width="49%" alt="Red screen, camera 1, Program">
<img src="images/message.png" width="49%" alt="Green screen, camera 2, Preview, with the message Tighter and a Got it button">
</p>

- Messages from the director show on the same screen. Tap **Got it** to answer.
- Tap **Help!** to call someone over.

## Which switchers it works with

| Switcher | Status |
|---|---|
| Blackmagic ATEM, through [Bitfocus Companion](https://bitfocus.io/companion) | Working, in testing |
| Blackmagic ATEM, connected directly | Planned |
| Ross and others that send TSL tally | In the works |

## What you'll need

- An ATEM switcher, and a computer running Bitfocus Companion
- A Hub, which runs the dashboard and the phones
- One Wi-Fi network for everything

| | What it is | Status |
|---|---|---|
| **Tally Buddy Light L1** | The battery-powered tally light | In the works |
| **Tally Buddy Hub for Mac** | The Hub as an app, so there's no hardware to buy | First version, not tested yet |
| **Tally Buddy Hub for ESP32** | The Hub on a small, low-cost ESP32-C3 | Working, in testing |
| **Mobiles** | Any phone or tablet with a browser | Working, in testing |

## Questions or ideas

Open an [issue](https://github.com/buddychamberlin/tally-buddy/issues).

## Using it

The software is free to use, including on paid shows. Please don't sell it. The full terms are in [LICENSE](LICENSE).

© 2026 Tiny Leaf LLC. Tally Buddy isn't connected with Blackmagic Design, Bitfocus or Ross Video.
