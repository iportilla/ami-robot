# Ami robot setup guide

How to get Ami, an Engineered Arts Mesmer **Desktop Gen 3** robot, onto the network and online in Tritium.

Last updated: Dec 15, 2026

New to operating Ami? Coming from Furhat? Read [Ami 101](docs/ami-101.md). Developers porting Furhat Realtime API code: see [Accessing Ami vs the Furhat Realtime API](docs/ami-vs-furhat-realtime-api.md). Building for Ami (Agents, tools, Tritium MCP)? Start with the [intro to building for Ami](docs/intro-programming-ami.md). Teaching it? The [slides](slides/README.md) cover both, with speaker notes. Starting a project? Use the [kickoff meeting agenda](docs/kickoff-agenda.md).

## Overview

Ami runs from Tritium, the vendor's cloud platform at [tritiumrobot.cloud](https://tritiumrobot.cloud/). Getting it online takes three things: a DHCP address, outbound firewall rules, and a fast, stable internet link at the robot's location. No inbound port forwards are needed.

Before the robot arrives:

- Send the [Network setup for IT](https://docs.engineeredarts.co.uk/guide/getting_started/network_setup_for_it) page, and this guide, to the IT team.
- Choose Ethernet or Wi-Fi. The Desktop Gen 3 supports both, and the vendor recommends Ethernet for fixed installations.
- Ask Engineered Arts for the robot's MAC address if IT wants a DHCP reservation. It is available shortly before delivery.
- If possible, validate the site in advance with the [Network check tool](https://docs.engineeredarts.co.uk/guide/reference/hardware/network_check_tool).

## IP addressing and DHCP

Ami gets its address by DHCP. A static IP cannot be set on the robot itself.

- **Fixed address:** reserve one in DHCP using the robot's MAC address.
- **No reservation possible:** put a router between Ami and the network. Give the router a static IP and let it hand Ami an address by DHCP.
- **Base services:** the robot needs DHCP (UDP 67/68), DNS (UDP 53) and IPv4.

## How Ami's connections work

Ami starts every connection itself, so no inbound port forwards from the internet are needed. Tritium cloud brokers the link between Ami and the operator PC running Tritium UI.

![Ami connects out to Tritium over TCP 443. On the same LAN it links directly to the operator PC; across networks it uses STUN, and falls back to a TURN relay if STUN fails.](docs/connection-paths.png)

Put the operator PC on the same LAN as Ami where possible. On different networks, Ami tries STUN first and falls back to a TURN relay only if STUN fails.

## Firewall rules to request from IT

Allow every rule below: Engineered Arts recommends all of them so support can reach the robot. Write the rules with domain names where possible, because the vendor says the IPs can change at short notice.

| Needed for | Protocol and direction | Port | Destination (IP as of Sep 2026) |
| --- | --- | --- | --- |
| Daily operation: Tritium UI, connection setup, Tritium AI | TCP out | 443 | `tritiumrobot.cloud`; regions `uk.tritiumrobot.cloud` (18.134.18.162, 13.41.35.109), `us.tritiumrobot.cloud` (44.225.252.52, 44.229.49.140), `ap.tritiumrobot.cloud` (18.138.14.129, 18.136.55.137) |
| Daily operation: accurate time for authentication | TCP out | not stated | One or more of `time1.google.com` to `time4.google.com` |
| Daily operation: NAT traversal (STUN), when Ami and the operator PC are on different networks | UDP and TCP, in and out | 3478 | `stun.engineeredarts.co.uk` (35.177.202.92, legacy); `tritium-prod-stun.earts.dev` (13.43.153.64, EMEA); `tritium-us-prod-stun.earts.dev` (54.71.11.144, AMER); `tritium-ap-prod-stun.earts.dev` (47.128.94.237, APAC) |
| Support: package downloads and Engineered Arts remote access | TCP out | 2022 | `update.robot-thespian.co.uk` (51.24.101.175) |
| Support and some cross-network setups: TURN relay when STUN fails | UDP and TCP, in and out | 3478, 5349 | `turn.engineeredarts.co.uk` (35.177.202.92, legacy); `tritium-prod-turn.earts.dev` (13.43.153.64, EMEA); `tritium-us-prod-turn.earts.dev` (54.71.11.144, AMER); `tritium-ap-prod-turn.earts.dev` (47.128.94.237, APAC) |

Source: [Network setup for IT](https://docs.engineeredarts.co.uk/guide/getting_started/network_setup_for_it), last edited Sep 3, 2026. Check the page again before submitting the firewall request.

## Internet speed requirements

The robot's location needs at least 20 Mbit/s down and 10 Mbit/s up for conversation, and the connection has to be stable. Speech recognition, AI and voice synthesis all run in the cloud, so speed in both directions shapes how quickly Ami replies.

| Use | Download (Mbit/s) | Upload (Mbit/s) | Notes |
| --- | --- | --- | --- |
| Conversation and Tritium AI | 20 or more | 10 or more | Faster cuts the delay between speech and reply |
| [Telepresence](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_telepresence) | 10 minimum | 20 minimum | Higher strongly recommended; needed at the robot site and at the operator PC |
| Software updates, large transfers | As fast as available | As fast as available | Upload speed sets how long animation and asset transfers take |

- Run a speed test from the wall socket Ami will use, and compare the results with the table.
- Avoid guest Wi-Fi, heavy traffic shaping and VLANs that block the firewall ports above. Unstable links cause missed speech and long pauses even when headline speeds look fine.

Source: [Robot connectivity](https://docs.engineeredarts.co.uk/guide/getting_started/robot_connectivity#recommended-internet-speed).

## Connecting Ami: Ethernet or Wi-Fi

Ami connects by wired Ethernet (RJ45) or Wi-Fi. Use Ethernet for fixed installations and first-time setup: it is simpler and more reliable. Not sure which to use, or which robot you have? See [Network options for Ami](docs/network-options.md).

**Ethernet:** first finish hardware setup and power-on, then connect the cable at the rear panel, or at the docking station if Ami is docked:

- [Desktop Gen 3 cable connections](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen3#cable-connections): power and Ethernet at the rear panel
- [Docking Station cable connections](https://docs.engineeredarts.co.uk/guide/reference/hardware/mesmer_desktop_gen3_docking_station#cable-connections): when the robot is docked

**Wi-Fi (Desktop Gen 3 only):** a Desktop Gen 2 has no Bluetooth button, so use Ethernet or see the [other options](docs/network-options.md#option-3-wi-fi-bridge).

1. Install the Tritium Connect app ([App Store](https://apps.apple.com/us/app/tritium-connect/id6772118522), [Google Play](https://play.google.com/store/apps/details?id=com.engineeredarts.tritium.connect)).
2. Pair the phone with the robot using its [Bluetooth button](https://docs.engineeredarts.co.uk/guide/reference/hardware/desktop_robot_gen3#bluetooth-button).
3. Follow the prompts in the app to join the network.

## Confirming Ami is online

Ami is online once it appears in the Robots tab of Tritium UI.

1. Open [Tritium UI](https://tritiumrobot.cloud/) and go to the [Robots tab](https://docs.engineeredarts.co.uk/guide/reference/software/tritium_ui_robots).
2. Check that the robot is in the list.
3. Continue with [Configure in Tritium UI](https://docs.engineeredarts.co.uk/guide/getting_started#configure-in-tritium-ui) in the vendor's Getting Started guide.

If Ami does not appear, check the DHCP lease and the 443 rule to `tritiumrobot.cloud` first. Both are required before the robot can show up.

## Setup checklist

- [ ] Confirm the installation location, and whether Ami will use the docking station
- [ ] Get the MAC address from Engineered Arts and reserve an IP in DHCP
- [ ] Submit the firewall request to IT with the rules table above
- [ ] Run a speed test at the robot's socket: at least 20 Mbit/s down and 10 up
- [ ] Run the Network check tool, if Engineered Arts has loaned one
- [ ] Connect Ethernet at the rear panel or docking station, or join Wi-Fi through Tritium Connect
- [ ] Confirm Ami appears in the Tritium UI Robots tab
- [ ] Check that the operator PCs are on the same LAN as Ami, or that the STUN/TURN rules are open

## Open questions

- Ethernet or Wi-Fi at the installation site?
- Which network and VLAN will Ami join, and who in IT owns the firewall request?
- Will the operator PCs running Tritium UI be on the same LAN as the robot?
- Which Tritium region applies: EMEA, AMER or APAC?
- Is telepresence planned? It needs at least 20 Mbit/s upload at both ends.
