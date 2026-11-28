# Mobile Carrier Hotspot Block Bypass කිරීමේ සම්පූර්ණ මාර්ගෝපදේශය (Windows & Linux)

සමහර Mobile Network Operators ලා (උදා: Hutch, Airtel) ඔවුන්ගේ "Smartphone Only" හෝ ඇතැම් Unlimited පැකේජ් හරහා **Hotspot / Tethering** ලබා දීම තාක්ෂණිකව අවහිර (Block) කරයි. මෙම අවහිරතාවය මඟහරවා ගෙන Laptop හෝ Desktop පරිගණකයට අන්තර්ජාල පහසුකම් ලබා ගන්නා ආකාරය පියවරෙන් පියවර පහත දැක්වේ.

---

## 1. Operators ලා Hotspot Block කරන්නේ කෙසේද? (තාක්ෂණික පසුබිම)

ඔවුන් ප්‍රධාන ක්‍රම 4ක් (Layered Detection) භාවිතා කරයි:
1. **Tethering APN Flag (`dun`):** දුරකථනයේ Hotspot On කළ විට Android පද්ධතිය මගින් Network එකට දන්වන්නේ මෙය Tethering data බවයි. එවිට එම traffic එක වෙනම නාලිකාවකට යොමු කර අවහිර කරයි.
2. **TTL (Time To Live) & IPv6 Hop Limit:** දුරකථනයෙන් කෙලින්ම යන දත්ත පැකට්ටුවක TTL අගය `64` කි. Hotspot හරහා පරිගණකයකට යන විට එය `63` බවට පත්වේ. Network firewall එක මගින් `63` අගය ඇති පැකට් අවහිර කරයි.
3. **Deep Packet Inspection (DPI) & TLS Fingerprinting:** පරිගණකයේ Browser එකකින් යන HTTP User-Agent සහ TLS handshake රටාව දුරකථන App එකකට වඩා වෙනස් බැවින් firewall එක මගින් port 80/443 (Websites) අවහිර කරයි.

---

## 2. පළමු පියවර: Android දුරකථනයේ `tether_dun_required` අක්‍රිය කිරීම (ADB හරහා)

මෙමගින් දුරකථනය Hotspot දත්ත වෙනම APN එකකට යැවීම නවත්වයි. (මෙය කළ යුත්තේ එක් වරක් පමණි).

### දුරකථනය සූදානම් කිරීම:
1. දුරකථනයේ **Settings > About phone** වෙත ගොස් **Build number** (හෝ MIUI/HyperOS version) මත 7 වරක් Tap කර *Developer Options* සක්‍රිය කරන්න.
2. **Settings > Additional settings > Developer options** වෙත ගොස් **USB debugging** On කරන්න.
3. USB Cable එකක් මගින් දුරකථනය පරිගණකයට සම්බන්ධ කර දුරකථන තිරයේ දිස්වන *"Allow USB debugging?"* පණිවිඩයට **Allow** ලබා දෙන්න.

### Linux (Ubuntu / Zorin OS / Debian) මගින්:
Terminal එක විවෘත කර පහත commands ඇතුළත් කරන්න:
```bash
sudo apt update && sudo apt install adb -y
adb shell settings put global tether_dun_required 0
```

### Windows මගින්:
1. Google වෙතින් **Android SDK Platform Tools** බාගත කර Extract කරගන්න.
2. Extract කළ folder එක තුළ Address bar එකේ `cmd` ලෙස type කර Enter ඔබන්න.
3. Command Prompt එකේ පහත command එක ඇතුළත් කරන්න:
```cmd
adb shell settings put global tether_dun_required 0
```
*සටහන: ඉහත command එක run කිරීමෙන් පසු දුරකථනය **Restart** කරන්න.*

---

## 3. දෙවන පියවර: පරිගණකයේ TTL සහ IPv6 Hop Limit අගය `65` කිරීම

දුරකථනයෙන් අගය 1ක් අඩු වූ පසු Network tower එකට `64` ලෙස දිස්වීමට පරිගණකයේ අගය `65` කළ යුතුය.

### Linux සඳහා:
තාවකාලිකව සැකසීමට (Reboot කළ විට reset වේ):
```bash
sudo sysctl -w net.ipv4.ip_default_ttl=65
for f in /proc/sys/net/ipv6/conf/*/hop_limit; do echo 65 | sudo tee "$f"; done
```

**ස්ථිරවම සැකසීමට (Permanent):**
```bash
echo -e "net.ipv4.ip_default_ttl=65\nnet.ipv6.conf.all.hop_limit=65\nnet.ipv6.conf.default.hop_limit=65" | sudo tee /etc/sysctl.d/99-hotspot-ttl.conf && sudo sysctl --system
```

### Windows සඳහා:
**Command Prompt (Run as Administrator)** විවෘත කර පහත commands දෙක ඇතුළත් කරන්න (මෙය ස්ථිරවම save වේ):
```cmd
netsh int ipv4 set glob defaultcurhoplimit=65
netsh int ipv6 set glob defaultcurhoplimit=65
```
*(පෙර තිබූ තත්ත්වයට පත් කිරීමට අවශ්‍ය නම් `65` වෙනුවට `128` යොදා නැවත run කරන්න).*

---

## 4. තෙවන පියවර: DPI අවහිරතාවය මඟහැරීම (Every Proxy භාවිතය)

ඉහත පියවර දෙකෙන් පසු `ping 8.8.8.8` වැඩ කළත් Websites load නොවන්නේ නම්, Operator විසින් DPI මගින් Browser traffic අවහිර කර ඇත. එය මඟහැරීමට පහත පියවර අනුගමනය කරන්න:

### A. දුරකථනයේ සැකසුම්:
1. Google Play Store වෙතින් **Every Proxy** (නොමිලේ ලබා දෙන) App එක Install කරගන්න.
2. දුරකථනයේ **Portable Hotspot** On කර පරිගණකය ඊට සම්බන්ධ (Connect) කරන්න.
3. Every Proxy App එක විවෘත කර **HTTP Proxy** (HTTP & HTTPS Proxy Server) switch එක **On** කරන්න.
   * එහි **Port: `8080`** ලෙස දිස්වනු ඇත.
   * **Application Settings > Fix** ඔබා Battery Optimization ඉවත් කරන්න (Screen off වූ විට disconnect වීම වැළැක්වීමට).

### B. පරිගණකයට අදාළ නිවැරදි Hotspot IP එක සොයා ගැනීම:
* **Linux:** Terminal එකේ `ip route | grep default` type කරන්න. `default via 192.168.x.x` (හෝ `10.x.x.x`) ලෙස පෙන්වන IP එක සටහන් කරගන්න.
* **Windows:** Command Prompt එකේ `ipconfig` type කරන්න. Wireless LAN adapter Wi-Fi යටතේ ඇති **Default Gateway** IP එක (උදා: `192.168.43.1`) සටහන් කරගන්න.

### C. පරිගණකයේ Proxy සැකසීම:

#### Linux (Ubuntu / Zorin OS):
1. **Settings > Network > Network Proxy** වෙත යන්න.
2. **Manual** තෝරන්න.
3. **HTTP Proxy** සහ **HTTPS Proxy** යන දෙකටම ඉහත සොයාගත් Gateway IP එක සහ Port එක ලෙස `8080` ඇතුළත් කරන්න.

#### Windows 10 / 11:
1. **Settings > Network & internet > Proxy** වෙත යන්න.
2. **Manual proxy setup** යටතේ ඇති **Use a proxy server** -> **Set up** (හෝ Edit) click කරන්න.
3. **Use a proxy server** On කර, **Proxy IP address** තැනට ඉහත සොයාගත් Gateway IP එකත්, **Port** තැනට `8080` ලෙසත් දී **Save** කරන්න.

---

## ⚠️ වැදගත් මතක් කිරීමක්
ඔබ නැවත වෙනත් සාමාන්‍ය Wi-Fi හෝ Fiber Router එකකට සම්බන්ධ වන විට, පරිගණකයේ **Manual Proxy** සැකසුම **Off / Disabled** කිරීමට අමතක නොකරන්න. නැතහොත් අනෙකුත් Wi-Fi වලින් අන්තර්ජාලයට පිවිසීමේදී *Proxy Connection Failed* දෝෂය ඇතිවේ.