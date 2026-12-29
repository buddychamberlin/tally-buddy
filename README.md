# Tally Buddy

**Tally for your camera operators, on the phones they already have.**

Tally Buddy shows each operator when they're live and when they're next. It runs on your own Wi-Fi, and there's no app to install. It works with Blackmagic ATEM switchers through [Bitfocus Companion](https://bitfocus.io/companion).

> **Early version.** It's still being built and tested, and there's nothing to download yet. Treat it as a backup, not your only tally.

<p>
<img src="images/teaser-phone.png" width="32%" alt="Two phones used as tally lights, one red for program and one green for preview">
<img src="images/teaser-dashboard.png" width="32%" alt="The dashboard on a laptop, with a message on an operator's phone">
<img src="images/teaser-light.png" width="32%" alt="Illustration of the Tally Buddy Light on an operator's monitor">
</p>

## For operators

Open `tallybuddy.local` in the phone's browser and pick a camera. The whole screen turns red on program and green on preview.

<p>
<img src="images/program.png" width="49%" alt="Red screen, camera 1, Program">
<img src="images/message.png" width="49%" alt="Green screen, camera 2, Preview, with the message Tighter and a Got it button">
</p>

- Messages from the director show on the same screen. Tap **Got it** to answer.
- Tap **Help!** to call someone over.

## For the tech table

Open the dashboard on a laptop to see every camera at once, up to 8.

![Overview with eight cameras, one on program, one on preview and one asking for help](images/overview.png)

Send a quick message, or type your own, to one camera or all of them.

![Messages page with quick messages such as Tighter, Wider and Check focus](images/messages.png)

See the battery, Wi-Fi signal and connection of each Light.

![Lights page with two Lights](images/lights.png)

The names and addresses in these pictures are made up.

## The parts

| | What it is | Status |
|---|---|---|
| **Tally Buddy Hub for Mac** | An app that runs everything from a Mac, with no board needed. Phones and the dashboard connect to it | First version, not tested yet |
| **Tally Buddy Hub** | A small board that runs everything. Phones and the dashboard connect to it | Working, in testing |
| **Mobiles** | Any phone or tablet with a browser | Working, in testing |
| **Tally Buddy Light L1** | A battery-powered light for the operator's monitor. The picture above is an illustration | In the works |

## What you'll need

- A Blackmagic ATEM switcher
- A computer running Bitfocus Companion, connected to the ATEM
- One Wi-Fi network for the phones, the Hub and Companion

## Questions or ideas

Open an [issue](https://github.com/buddychamberlin/tally-buddy/issues).

## Using it

Free to use, including on paid shows. Please don't sell it. The full terms are in [LICENSE](LICENSE).

© 2026 Tiny Leaf LLC. Tally Buddy isn't connected with Blackmagic Design or Bitfocus.
