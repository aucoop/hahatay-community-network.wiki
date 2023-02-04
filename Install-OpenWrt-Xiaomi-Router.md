Openwrt page: https://openwrt.org/inbox/toh/xiaomi/r4ac

Clone: https://github.com/acecilia/OpenWRTInvasion

```
virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 remote_command_execution_vulnerability.py
```

Make sure router is in default state (after configuring it initially)

Make sure router is using default IP `192.168.31.1`

Try again if first time does not work

Run `curl --insecure link_to_snapshot > /tmp/sysupgrade.bin`

Make sure is `snapshot` image and not `initramfs`

