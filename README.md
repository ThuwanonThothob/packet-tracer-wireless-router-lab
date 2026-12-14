# Packet Tracer Lab: Configure a Wireless Router and Clients

A home network built and configured in Cisco Packet Tracer: cabling a cable-modem connection, configuring a home wireless router (DHCP, admin credentials, Wi-Fi with WPA2), and verifying internet access from wired and wireless clients.

**Tools:** Cisco Packet Tracer · **Topics:** Home/SOHO networking, DHCP, WLAN, WPA2 Personal, default gateway, connectivity testing

---

## Scenario

A friend (Natsumi) needs her new home connected to the cable TV network. The task: connect the correct cables, configure a home wireless router to hand out IP addresses, and set up a secured wireless LAN.

## Topology

| Device | Connects to | Cable | Ports |
|---|---|---|---|
| Cable Splitter | Cable Modem | Coaxial | Coaxial1 → Port 0 |
| Cable Splitter | TV | Coaxial | Coaxial2 → Port 0 |
| Cable Modem | Home Wireless Router | Copper straight-through | Port 1 → Internet |
| Office PC | Home Wireless Router | Copper straight-through | FastEthernet0 → GigabitEthernet 1 |
| Bedroom PC | Home Wireless Router | Copper straight-through | FastEthernet0 → GigabitEthernet 2 |
| Laptop | Home Wireless Router | Wi-Fi (2.4 GHz) | SSID `MyHome` |

![Topology](screenshots/01-topology.png)

## Configuration summary

| Setting | Value |
|---|---|
| DHCP maximum number of users | 10 |
| Router admin password | changed from the default (`admin`) |
| 2.4 GHz radio | Enabled |
| SSID | `MyHome` |
| Wireless security | WPA2 Personal |

> Credentials in this repo are lab values for a simulation. On real devices, change default passwords immediately and never publish real credentials.

---

## Step-by-step guide

### Part 1: Connect the devices

1. **Coaxial cables**
   - Cable Splitter `Coaxial1` → Cable Modem `Port 0`
   - Cable Splitter `Coaxial2` → TV `Port 0`
   - Turn the TV **ON**. A TV program image confirms the connection is correct.
2. **Network cables** (copper straight-through)
   - Cable Modem `Port 1` → Home Wireless Router `Internet` port
   - Office PC `FastEthernet0` → Router `GigabitEthernet 1`
   - Bedroom PC `FastEthernet0` → Router `GigabitEthernet 2`

![Cabling complete](screenshots/02-cabling.png)

### Part 2: Configure the wireless router

**2.1 Access the router GUI**
1. On Office PC: **Desktop → IP Configuration → DHCP**. Wait until the IPv4 address starts with `192` (use *Fast Forward Time* if needed).
2. Note the **Default Gateway**. This is the router's address.
3. Open **Web Browser**, enter the gateway address, and log in with the default credentials.

**2.2 Basic settings**
1. **Setup** tab → *Maximum Number of Users* = `10` → **Save Settings**.
2. **Administration** tab → set a new admin password → **Save Settings** → log in again with the new password.

**2.3 Wireless LAN**
1. **Wireless** tab → 2.4 GHz **Enable**.
2. Change *Network Name (SSID)* to `MyHome` → **Save Settings**.
3. **Wireless → Wireless Security** → 2.4 GHz **WPA2 Personal** → enter a passphrase → **Save Settings**.

![Router wireless settings](screenshots/03-router-wireless.png)

> Every page of the router GUI must be saved separately.

### Part 3: Configure clients and test

1. **Laptop (wireless):** Desktop → PC Wireless → Connect → select `MyHome` → enter the pre-shared key → Connect. Link Information shows a successful connection; the IP starts with `192`.
2. **Office PC:** open `skillsforall.srv` in the Web Browser.
3. **Bedroom PC:** IP Configuration → **DHCP**, confirm IP starts with `192`, then open `skillsforall.srv`.

![Laptop connected](screenshots/04-laptop-connected.png)
![Web page loads](screenshots/05-connectivity-test.png)

---

## Verification

| Test | Expected result |
|---|---|
| TV status ON | TV program image appears |
| Office PC IP configuration | `192.x.x.x` from DHCP |
| Bedroom PC IP configuration | `192.x.x.x` from DHCP |
| Laptop Wi-Fi link | Connected to access point, IP `192.x.x.x` |
| Browse `skillsforall.srv` | Page loads on Laptop, Office PC, Bedroom PC |

## Troubleshooting

| Problem | Fix |
|---|---|
| Client IP does not start with `192` | Click *Fast Forward Time*; toggle IP Configuration between Static and DHCP |
| Lost connection to router GUI after saving | Click **Go** again; refresh DHCP on the PC; log in again |
| `MyHome` not visible on the laptop | Radio not enabled or SSID not saved. Check the router and click *Refresh* in PC Wireless |
| Wi-Fi connection fails | Passphrase mismatch (case-sensitive). Enter it in the *Pre-shared Key* field |
| Settings reset after leaving a page | **Save Settings** was not clicked on that page |
| TV shows no image | Wrong coaxial ports, or TV status is not ON |

## What I learned

- Physical layer: coaxial vs. copper straight-through cables and when each is used
- A home router combines a switch, wireless access point, DHCP server, and gateway
- DHCP assigns addresses automatically; limiting the pool controls how many devices can join
- The default gateway is the device that provides access to outside networks
- Basic wireless security: change default credentials, use WPA2 with a passphrase
- Verifying connectivity from wired and wireless clients

## Files

```
.
├── README.md
├── wireless-router-lab.pkt      # Packet Tracer file
└── screenshots/
    ├── 01-topology.png
    ├── 02-cabling.png
    ├── 03-router-wireless.png
    ├── 04-laptop-connected.png
    └── 05-connectivity-test.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Configure a Wireless Router and Clients*.
