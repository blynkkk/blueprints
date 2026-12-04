# Modbus RTU Gateway

## Introduction

This Blueprint turns an industrial Linux gateway with an RS485 port into a
Blynk Modbus gateway. Sensors, energy meters, relays, drives and PLCs that
speak Modbus RTU are wired to the gateway, and their readings and controls
appear in Blynk, with no code to write.

Which registers to read and write is not built into the gateway. It is a
configuration you edit in Blynk, from the device's dashboard, and the
gateway picks up changes within seconds, without a restart. You can also
let an AI assistant find your devices and write that configuration for
you.

The data path:

Modbus RTU devices → RS485 → gateway → Blynk.Cloud → web dashboard and mobile app

## Prerequisites

**Hardware**

* A gateway running Linux with Docker support, Bluetooth and an RS485
  port. Tested:
  * **Robustel EG series** with RobustOS Pro (EG5120; the EG5100 is
    supported too, order it with Bluetooth). The installer sets up its
    RS485 ports and Bluetooth for you.
  * Other Debian or Ubuntu gateways, such as a Raspberry Pi with a
    USB-RS485 adapter.
* One or more Modbus RTU devices, and their register map (from the
  datasheet), or at least the model name.
* Twisted-pair cable for RS485.

**Accounts and apps**

* A Blynk account.
* The Blynk IoT app on an Android phone, to add the gateway over
  Bluetooth.

## Step 1 - Wire the RS485 devices

* Connect each device's **A (+)** to the gateway's **A** terminal and
  **B (-)** to **B**. Join GND as well if the device has one.
* Several devices can share one port, each with its own Modbus address.
  Two ports are two separate buses.
* Note each device's Modbus address and serial settings (baud rate,
  parity). Many devices ship at address 1, 9600 baud, 8N1.
* On the Robustel EG series the terminal block is labelled `TXD1/A1`,
  `RXD1/B1`, `GND1` for COM1, and the same for COM2. The bias resistors
  are on the board, and Robustel advise no 120 Ω terminator for cables up
  to 1200 m at 9600 baud.

If a device doesn't answer later, A and B swapped is the most common
cause.

## Step 2 - Prepare the gateway

**Robustel EG series:** connect a laptop to the gateway's LAN port and
open `https://192.168.0.1`. Then:

1. Set up the internet connection (Ethernet WAN, Wi-Fi or cellular) and
   check that it's online.
2. Create a user with administrator (sudo) rights, to log in over SSH.
3. Optional: to manage the gateway over its WAN link instead of the LAN
   cable, go to **Network → Firewall**, edit the **external** zone and
   turn on **SSH Access** and **HTTPS Access**. Leave these off when the
   WAN has a public IP address.

You don't need to change the serial port or Bluetooth settings: the
installer does that.

**Other Linux gateways:** make sure the gateway is online, Bluetooth is
on, and you can log in with a user that can use `sudo`.

## Step 3 - Install the gateway software

Using this Blueprint added a **Modbus Gateway** template to your Blynk
account. Find its template ID: in the Blynk Console, go to **Developer
Zone → My Templates → Modbus Gateway**. The **Info** tab shows it, in
the form `TMPLxxxxxxxx`.

Log in to the gateway over SSH and run this, with your template ID in
place of `TMPLxxxxxxxx`:

```sh
curl -fsSL https://raw.githubusercontent.com/Blynk-Technologies/modbus-gateway-install/main/install.sh | sudo BLYNK_TEMPLATE_ID=TMPLxxxxxxxx bash
```

The installer installs Docker if needed, downloads the gateway (about
40 MB), and starts it so that it restarts by itself after a reboot. On a
Robustel EG gateway it also switches COM1 and COM2 to RS485 and turns
Bluetooth on. On other gateways it lists the serial ports and asks which
one the RS485 bus is on.

It finishes with "Now pair it". Running the install command again later
(the template ID can be left out then) updates the gateway and keeps its
settings.

## Step 4 - Add the gateway in the Blynk app

You don't need the **Activate device** button on this Blueprint page,
and there is nothing to upload: the gateway gets its credentials over
Bluetooth.

1. In the Blynk app, tap **Add device** and choose to find devices
   nearby.
2. Pick the gateway. It appears as **Blynk Modbus Gateway-XXXX**, and is
   added to your Modbus Gateway template.

The gateway connects over its own internet link and shows as online in
Blynk within a few seconds. It also reports its own health: CPU, memory,
disk, CPU temperature, uptime, IP address and model.

## Step 5 - Configure your Modbus devices

Every reading or control is a **point**: a Modbus register, how to decode
it, and the Blynk datastream it goes to. Each point needs a datastream
on the template. This Blueprint includes **Temperature** (V10),
**Humidity** (V11) and **Relay** (V12) as examples; add datastreams for
your own values in the template first.

### Option A - With an AI assistant

Blynk's AI assistant, or Claude with the Blynk connector, can set the
devices up for you. Tell it what's connected in your own words, for
example:

> My Modbus gateway "Modbus Gateway XXXX" is online in Blynk. On COM1
> there's an XY-MD02 temperature and humidity sensor. Can you set it up
> so I can see temperature and humidity?

A model name, a datasheet page or a photo of the device label is enough.
The assistant scans the bus, reads the registers live to confirm the
register map and scaling, creates the datastreams, and writes the
gateway's configuration once you say go. It asks before writing to any
output. In our tests this took 5-8 minutes.

### Option B - With the Modbus Console

Open the device in the Blynk Console and go to the **Modbus Config**
dashboard tab.

1. **Ports** tab: set each port's baud rate and parity to match your
   devices.
2. **Test** tab: **Scan** a port to find which addresses answer, then
   **Read** a few registers to check you have the right ones.
3. **Points** tab: add a point for each value, choosing the port, slave
   address, register type and address, data type, scale and target
   datastream. Mark writable points (relays, setpoints) as writes.
4. **Save**. The gateway applies the new configuration straight away, and
   values start arriving on their datastreams.

The configuration holds up to about 20 points per gateway.

## Step 6 - Dashboards and alerts

* Add widgets for your datastreams to the web dashboard and the mobile
  app (a Switch widget for a relay needs an Integer datastream, 0-1).
* The gateway sends a **Modbus device not responding** event when a
  device stops answering, and **Modbus device OK again** when it
  recovers. Turn on notifications for them in the template's Events if
  you want to be alerted.

## Troubleshooting

* **The app can't find the gateway:** check that Bluetooth is on (on a
  Robustel gateway, the Bluetooth page of the web UI). The gateway
  advertises for 5 minutes at a time and then starts again.
* **A device doesn't answer:** check that A and B are the right way
  round, and the device's address, baud rate and parity. Scan the port
  from the Modbus Console's Test tab.
* **`curl: (60) SSL certificate problem: certificate is not yet valid`:**
  the gateway's clock isn't set yet, usually just after power-on. Wait a
  minute and run the command again.
* **Logs:** `cd /opt/blynk-modbus-gateway && sudo docker compose logs -f`.
* **Start again:** delete the device in Blynk. The gateway notices,
  restarts and waits to be added again.
