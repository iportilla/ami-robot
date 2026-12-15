# Network options for Ami

Three ways to get Ami online, and which ones work on your robot. The short version: **use Ethernet if you can.**

Last updated: Dec 15, 2026

## Which robot do you have?

Look at the back. Desktop Gen 2 and Gen 3 robots have different panels.

| | Desktop Gen 2 (MD2) | Desktop Gen 3 (MD3) |
| --- | --- | --- |
| **Rear panel** | A computer panel with HDMI and USB ports, and a second panel below it with power, an audio jack and the power button | One panel, with a small Bluetooth button to the left of the Ethernet port |
| **Bluetooth button** | No | Yes |
| **Manual** | [Desktop Gen 2](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen2) | [Desktop Gen 3](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen3) |

Not sure? Give Engineered Arts the serial number on the rear panel and ask.

## Compare the options

| Option | Gen 2 | Gen 3 | Best for | Watch for |
| --- | --- | --- | --- | --- |
| [1. Ethernet](#option-1-ethernet) | Yes | Yes | Fixed installations, first-time setup, demos | Needs a working wall socket nearby |
| [2. Built-in Wi-Fi](#option-2-built-in-wi-fi-gen-3-only) | Not documented | Yes | A Gen 3 with no wall socket nearby | Set up with a phone app |
| [3. Wi-Fi bridge](#option-3-wi-fi-bridge) | Workaround | Workaround | A Gen 2 with no wall socket nearby | Not a vendor setup; needs IT approval |

Whichever you choose, the [firewall rules](../README.md#firewall-rules-to-request-from-it) and [internet speeds](../README.md#internet-speed-requirements) in the setup guide still apply. These options cover the link to the network only: Ami always needs its power cable.

## Option 1: Ethernet

Works on both robots. Engineered Arts calls it the simpler, more reliable choice.

```mermaid
flowchart LR
    L["Laptop<br/>web browser"] <--> T["Tritium UI<br/>in the cloud"]
    T <--> N["Network<br/>wall socket"]
    N <-->|Ethernet cable| A["Ami<br/>Gen 2 or Gen 3"]
```

1. Connect Ami's power supply, then run an Ethernet cable from its rear panel to the wall socket.
2. Turn Ami on and wait about a minute. Don't touch it while its face and neck move.
3. [Check that it's online](#check-that-its-online).

Lit Ethernet lights show only that the cable has a connection, not that Ami has reached Tritium.

## Option 2: Built-in Wi-Fi (Gen 3 only)

The phone sets up the Wi-Fi over Bluetooth. After that, Ami connects by itself and you control it from a browser.

```mermaid
flowchart LR
    P["Phone<br/>Tritium Connect app"] -.->|"Bluetooth, setup only"| A["Ami Gen 3"]
    A <-->|Wi-Fi| W["Building Wi-Fi"]
    W <--> T["Tritium UI<br/>in the cloud"]
    T <--> L["Laptop<br/>web browser"]
```

1. Install Tritium Connect from the [App Store](https://apps.apple.com/us/app/tritium-connect/id6772118522) or [Google Play](https://play.google.com/store/apps/details?id=com.engineeredarts.tritium.connect).
2. Turn Ami on and wait about a minute.
3. Hold Ami's [Bluetooth button](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen3#bluetooth-button) for 3 seconds. The same hold turns Bluetooth off again.
4. In the app, pair with the robot and follow the prompts to join the Wi-Fi.
5. [Check that it's online](#check-that-its-online).

**Don't confuse the two buttons.** A short press of the power button shuts Ami down, and holding it for 10 seconds cuts the power.

**On a Gen 2, this option isn't available.** The app is for Gen 3 robots, the robot has no Bluetooth button, and the Gen 2 manual covers Ethernet only.

## Option 3: Wi-Fi bridge

A Wi-Fi bridge is a small box, often a travel router, that joins the Wi-Fi and passes the connection on through an Ethernet port. Ami just sees a cable.

> Engineered Arts doesn't document this setup, and we haven't tested it. Try it well before a demo.

```mermaid
flowchart LR
    L["Laptop<br/>web browser"] <--> T["Tritium UI<br/>in the cloud"]
    T <--> W["Building Wi-Fi"]
    W <-.->|Wireless| B["Wi-Fi bridge<br/>next to the robot"]
    B <-->|Short Ethernet cable| A["Ami"]
```

1. **Ask IT first.** Is a bridge allowed, which Wi-Fi should it join, and whose MAC address needs registering: the bridge's, Ami's or both? Many campus networks block these devices.
2. **Choose a bridge that supports the network's sign-in.** Look for "client", "bridge" or "WISP" mode. If the Wi-Fi asks for a username and password, as eduroam does, the bridge must support WPA2 or WPA3-Enterprise. Many travel routers don't.
3. **Set up the bridge with a laptop.** Join the Wi-Fi, then check that the internet works through the bridge's Ethernet port. Ami needs to get its address by DHCP there.
4. **Test the speed** through the bridge, where the robot will sit.
5. **Shut Ami down** with a short press of the power button, then plug its Ethernet cable into the bridge's LAN port.
6. **Turn Ami on**, wait about a minute, and [check that it's online](#check-that-its-online).

**Live control may need extra rules.** Some bridges put Ami on their own small network, separate from your laptop. Ami then needs the STUN and TURN [firewall rules](../README.md#firewall-rules-to-request-from-it) for features such as Telepresence.

If a longer Ethernet cable would reach, use that instead.

## Check that it's online

Open [Tritium UI](https://tritiumrobot.cloud/), sign in and look for Ami in the **Robots** tab.

If it isn't there, check in this order:

1. Ami is on, and the Ethernet or bridge lights are lit.
2. The network gave Ami an IP address (DHCP).
3. Port 443 to `tritiumrobot.cloud` is open on that network.
4. With a bridge: a laptop plugged into the same port can open Tritium UI.

Still missing? Contact Engineered Arts with the robot's serial number.

## Questions for IT

- Is there a live wall socket where Ami will sit?
- Which network should Ami use, and does its MAC address need registering?
- Are the [firewall rules](../README.md#firewall-rules-to-request-from-it) open on that network? On the Wi-Fi too, if you use it?
- If there's no socket, is a Wi-Fi bridge allowed?

## Sources

- [Robot connectivity](https://docs.engineeredarts.co.uk/guide/getting_started/robot_connectivity): Ethernet on all robots, Wi-Fi on Desktop Gen 3
- [Desktop Gen 2 manual](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen2) and [Desktop Gen 3 manual](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen3)
- [Tritium Connect](https://apps.apple.com/us/app/tritium-connect/id6772118522): described as the app for Gen 3 robots

The Wi-Fi bridge section is general networking advice, not from the vendor.
