Getting WiFi up and running on a minimal Debian install

Figure out wifi :

```bash
ip link show
```

Edit `/etc/network/interfaces`:

```bash
auto <interface>
iface <interface> inet dhcp
    wpa-ssid <ssid>
    wpa-psk <password>
```

Reboot!