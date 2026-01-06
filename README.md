# Snapcast Client for Teufel Mynd Speaker

This guide shows how to turn a Teufel Mynd speaker into a wireless Snapcast receiver using a Raspberry Pi Zero 2 W.

![Front view](images/front.jpg)
![Side view](images/side.jpg)

## Features

- Wireless audio streaming via Snapcast
- Power-efficient: Pi only runs when speaker is on
- Hardware button support: volume control and mute via speaker buttons

## Prerequisites

- Running Snapcast server in your network ([Setup guide](https://github.com/snapcast/snapcast#installation))

## Hardware Required

- [Teufel Mynd speaker](https://teufel.de/mynd-107002004)
- Raspberry Pi Zero 2 W
- microSD card (8GB+)
- USB-C to Micro-USB cable ([example](https://www.amazon.de/dp/B0FWQZHZJP))

## Installation

### 1. Prepare Raspberry Pi

Install [DietPi](https://dietpi.com/docs/install/) on the microSD card:
- Configure WiFi auto-connect
- Enable SSH access

### 2. Hardware Setup

1. Insert microSD card into Pi
2. Connect Pi to Mynd speaker using USB cable
   - **Important**: Use the middle Micro-USB port (between HDMI and the other USB port)
3. Power on the speaker

### 3. Configure Audio

SSH into the Pi (default user: `dietpi`):

```bash
ssh dietpi@<pi-ip-address>
```

Run `dietpi-config` and configure audio:
1. Navigate to `Audio Options`
2. Select `Sound card` → scroll to bottom → select `Teufel MYND`
3. Verify it shows: `Sound card: [hw:1,0]`

Confirm with:
```bash
sudo aplay -l
```

### 4. Install Snapclient

Follow the [DietPi Snapcast installation guide](https://dietpi.com/docs/software/media/#snapcast-client).

Configure Snapclient by editing `/etc/default/snapclient`:

```bash
SNAPCLIENT_OPTS="-h <snapserver-ip> -p 1704 -s 3"
```

**Note**: Find your audio sink index using `snapclient -l`. The `-s 3` refers to the softvol mixer (see next step).

### 5. Volume Limiting (Optional but Recommended)

By default, even 1-2% volume in Snapcast is quite loud. Add a software volume limiter:

Create `/etc/asound.conf`:

```bash
sudo nano /etc/asound.conf
```

Add:

```
pcm.!default {
    type plug
    slave.pcm "softvol"
}

pcm.softvol {
    type softvol
    slave {
        pcm "plughw:CARD=MYND,DEV=0"
    }
    control {
        name "Master"
        card "MYND"
    }
    max_dB 0.0
    min_dB -50.0
}
```

Test the audio:

```bash
speaker-test -c 2 -l 1
```

Open mixer and set volume limit:

```bash
alsamixer
```

Adjust the "Master" slider to your preferred maximum volume.

**Your speaker should now play Snapcast audio. Continue for hardware button support.**

## Hardware Button Control

### 6. Identify Button Device

Install evtest:

```bash
sudo apt-get install evtest
sudo evtest
```

Select `Actions MYND Consumer Control` (usually `/dev/input/event0`).

You should see available events like `KEY_VOLUMEUP`, `KEY_VOLUMEDOWN`, `KEY_PLAYPAUSE`.

### 7. Configure Button Mapping

Install triggerhappy:

```bash
sudo apt-get install triggerhappy
```

Create `/etc/triggerhappy/triggers.d/mynd.conf`:

```bash
sudo nano /etc/triggerhappy/triggers.d/mynd.conf
```

Add:

```
KEY_VOLUMEUP      1    /usr/local/bin/snapcast-ctl.sh up
KEY_VOLUMEDOWN    1    /usr/local/bin/snapcast-ctl.sh down
KEY_PLAYPAUSE     1    /usr/local/bin/snapcast-ctl.sh mute
```

### 8. Create Control Script

Create `/usr/local/bin/snapcast-ctl.sh`:

```bash
sudo nano /usr/local/bin/snapcast-ctl.sh
```

Add:

```bash
#!/bin/bash

# Configuration
CLIENT_ID="<your-pi-mac-address>"  # Get with: cat /sys/class/net/wlan0/address
SERVER_URL="http://<snapserver-ip>:1780/jsonrpc"
STEP=5

# Get current status
STATUS=$(curl -s --http0.9 -X POST -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"Client.GetStatus\",\"params\":{\"id\":\"$CLIENT_ID\"}}" $SERVER_URL)

# Extract current values
CURRENT_VOL=$(echo $STATUS | grep -oP '"percent":\s*\K[0-9]+')
CURRENT_MUTE=$(echo $STATUS | grep -oP '"muted":\s*\K(true|false)')

case "$1" in
    up)
        NEW_VOL=$((CURRENT_VOL + STEP))
        [ $NEW_VOL -gt 100 ] && NEW_VOL=100
        curl -s --http0.9 -X POST -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"Client.SetVolume\",\"params\":{\"id\":\"$CLIENT_ID\",\"volume\":{\"percent\":$NEW_VOL,\"muted\":false}}}" $SERVER_URL
        ;;
    down)
        NEW_VOL=$((CURRENT_VOL - STEP))
        [ $NEW_VOL -lt 0 ] && NEW_VOL=0
        curl -s --http0.9 -X POST -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"Client.SetVolume\",\"params\":{\"id\":\"$CLIENT_ID\",\"volume\":{\"percent\":$NEW_VOL,\"muted\":false}}}" $SERVER_URL
        ;;
    mute)
        TARGET_MUTE=$([ "$CURRENT_MUTE" == "true" ] && echo "false" || echo "true")
        curl -s --http0.9 -X POST -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"Client.SetVolume\",\"params\":{\"id\":\"$CLIENT_ID\",\"volume\":{\"muted\":$TARGET_MUTE}}}" $SERVER_URL
        ;;
esac
```

Make executable and restart service:

```bash
sudo chmod +x /usr/local/bin/snapcast-ctl.sh
sudo systemctl restart triggerhappy
```

## Done

Your Teufel Mynd speaker now functions as a Snapcast client with full hardware button support.

## Troubleshooting

- **No audio**: Check `aplay -l` and verify sound card selection
- **Buttons not working**: Verify device with `evtest` and check triggerhappy logs: `journalctl -u triggerhappy`
- **Connection issues**: Ensure Pi and Snapserver are on the same network

## Credits

- [Snapcast](https://github.com/snapcast/snapcast) by badaix
- [DietPi](https://dietpi.com/) by MichaIng and team



