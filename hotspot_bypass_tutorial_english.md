# Complete Guide to Bypassing Mobile Carrier Hotspot Blocks (Windows & Linux)

Many mobile network operators (such as Hutch, Airtel, etc.) restrict **Hotspot / Tethering** on "Smartphone Only" or specific unlimited data plans. This guide explains the technical mechanisms behind these blocks and provides step-by-step instructions to bypass them on both **Linux** and **Windows**.

---

## 1. How Carriers Detect and Block Hotspot Traffic

Carriers typically use a multi-layered detection approach:
1. **Tethering APN Flag (`dun`):** When you enable a mobile hotspot, Android notifies the carrier via a dedicated APN flag (`tether_dun_required`). The carrier then routes this traffic separately and blocks it.
2. **TTL (Time To Live) & IPv6 Hop Limit:** Packets originating directly from a smartphone have a default TTL of `64`. When routed through a hotspot to a laptop, the phone decrements the TTL by 1, making it `63`. Carrier firewalls drop packets arriving with a TTL of `63`.
3. **Deep Packet Inspection (DPI) & TLS Fingerprinting:** Even if ICMP (`ping`) works, carrier firewalls inspect HTTP `User-Agent` headers and TLS handshakes (JA3 fingerprints) to distinguish desktop browsers from mobile apps, blocking ports 80 and 443.

---

## 2. Step 1: Disable the Tethering APN Flag (`dun`) via ADB

This prevents Android from flagging hotspot data to the carrier. (You only need to do this once per phone).

### Prepare Your Android Phone:
1. Go to **Settings > About phone** and tap **Build number** (or OS version) 7 times to enable *Developer Options*.
2. Go to **Settings > Additional settings (or System) > Developer options** and enable **USB debugging**.
3. Connect your phone to your PC via a USB cable and tap **Allow** on the *"Allow USB debugging?"* prompt on your phone screen.

### On Linux (Ubuntu / Zorin OS / Debian):
Open the Terminal and run:
```bash
sudo apt update && sudo apt install adb -y
adb shell settings put global tether_dun_required 0
```

### On Windows:
1. Download the official **Android SDK Platform Tools** ZIP from Google and extract it.
2. Open the extracted folder, type `cmd` in the File Explorer address bar, and press Enter.
3. In the Command Prompt, run:
```cmd
adb shell settings put global tether_dun_required 0
```
*Note: **Restart** your phone after executing this command.*

---

## 3. Step 2: Set Computer TTL and IPv6 Hop Limit to `65`

Setting the computer's TTL/Hop Limit to `65` ensures that after the phone decrements it by 1, the packets arrive at the carrier tower with a standard mobile TTL of `64`.

### On Linux:
**Temporary (resets on reboot):**
```bash
sudo sysctl -w net.ipv4.ip_default_ttl=65
for f in /proc/sys/net/ipv6/conf/*/hop_limit; do echo 65 | sudo tee "$f"; done
```

**Permanent (persists across reboots):**
```bash
echo -e "net.ipv4.ip_default_ttl=65\nnet.ipv6.conf.all.hop_limit=65\nnet.ipv6.conf.default.hop_limit=65" | sudo tee /etc/sysctl.d/99-hotspot-ttl.conf && sudo sysctl --system
```

### On Windows:
Open **Command Prompt as Administrator** and run the following commands (these persist across reboots):
```cmd
netsh int ipv4 set glob defaultcurhoplimit=65
netsh int ipv6 set glob defaultcurhoplimit=65
```
*(To revert to Windows defaults later, replace `65` with `128` and run the commands again).*

---

## 4. Step 3: Bypass DPI Web Blocking Using "Every Proxy"

If `ping 8.8.8.8` succeeds after Steps 1 and 2, but websites still fail to load, the carrier is using DPI to block desktop browser signatures. Routing your laptop's traffic through a local proxy app on the phone masks all traffic as native mobile app traffic.

### A. Configure the Phone:
1. Install **Every Proxy** (free) from the Google Play Store.
2. Turn on your phone's **Portable Hotspot** and connect your laptop to it.
3. Open **Every Proxy** and toggle **HTTP Proxy** (HTTP & HTTPS Proxy Server) **On**.
   * Note the **Port** (default is `8080`).
   * Tap **Fix** under *Application Settings* to disable battery optimization so the proxy doesn't sleep when the screen turns off.

### B. Find Your Phone's Hotspot Gateway IP:
* **Linux:** Open Terminal and run `ip route | grep default`. Note the IP address after `default via` (e.g., `192.168.43.1` or `10.x.x.x`).
* **Windows:** Open Command Prompt and run `ipconfig`. Note the **Default Gateway** IP under your Wireless LAN adapter Wi-Fi.

### C. Configure Proxy Settings on Your Computer:

#### On Linux (Ubuntu / Zorin OS):
1. Open **Settings > Network > Network Proxy**.
2. Select **Manual**.
3. Enter your Phone's Gateway IP and Port `8080` for both **HTTP Proxy** and **HTTPS Proxy**.

#### On Windows 10 / 11:
1. Open **Settings > Network & internet > Proxy**.
2. Under **Manual proxy setup**, click **Set up** (or Edit) next to *Use a proxy server*.
3. Toggle **Use a proxy server** to **On**, enter your Phone's Gateway IP in the **Proxy IP address** field, enter `8080` in the **Port** field, and click **Save**.

---

## ⚠️ Important Reminder
When switching back to a regular Wi-Fi network or home router, remember to turn **Off / Disable** the **Manual Proxy** setting on your computer; otherwise, you will encounter a *Proxy Connection Failed* error.