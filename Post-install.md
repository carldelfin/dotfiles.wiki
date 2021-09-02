## 1. Getting WiFi up and running on a minimal Debian install

Figure out wifi interface name:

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

## 2. Rest of build

## 3. Syncthing

`localhost:8384`

## 4. No password prompt?

`gpg-connect-agent reloadagent /bye`

## 5. Zotero

Zotero connector for Firefox and Libreoffice

https://retorque.re/zotero-better-bibtex/

## Git

Username and email

```bash
git config --global pull.rebase false
git config --global user.email <private e-mail>
git config --global user.name carldelfin
```

Make sure SSH works

`ssh -T git@github.com`

