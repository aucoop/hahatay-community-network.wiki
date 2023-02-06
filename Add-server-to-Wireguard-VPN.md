Login ssh into server:

```
ssh user@IP_ADDRESS
```

Wireguard conf file `wg0.conf`:

```bash
sudo su
apt install wireguard
```

```bash
sudo mkdir /etc/wireguard
```

```bash
sudo echo "
[Interface]  
PrivateKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Address = 10.0.0.7/24
DNS = 1.1.1.1,1.0.0.1


[Peer]
PublicKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
PresharedKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
Endpoint = wg.server.com:51820" > /etc/wireguard/wg0.conf
```

```bash
sudo apt install wireguard
```

```bash
sudo wg-quick up wg0
```

In Ubuntu 20.04 I found a problem with `resolvconf` [Ref](https://superuser.com/questions/1500691/usr-bin-wg-quick-line-31-resolvconf-command-not-found-wireguard-debian)

Creating this simlink solves the error: 

```bash
ln -s /usr/bin/resolvectl /usr/local/bin/resolvconf
```