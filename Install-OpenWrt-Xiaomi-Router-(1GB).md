[OpenWRT Xiaomi 1GB](https://openwrt.org/inbox/toh/xiaomi/xiaomi_mi_router_4a_gigabit_edition)

[Repo Exploit OpenWRT](https://github.com/acecilia/OpenWRTInvasion)

# Setting up default configuration of router
Make sure router is in default state (after configuring it initially). I followed this manual here https://manuals.plus/xiaomi/router-4a-gigabit-edition-manual. Make sure router is using default IP 192.168.31.1. I stetted up region as Spain because Senegal was not available, and you also need to accept Terms and Conditions (as always).

# Setting up your environment
```
virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Even though the default method of installation is the normal `pip install` command, I had to run the following due to connectivity issues:

``` 
pip3 install -r requirements.txt --default-timeout=100
```


# Running the exploit

When I ran the exploit, the prompts were different as per other users in Github. For example, I was not asked for the Stok value, but only the IP.

```
python3 remote_command_execution_vulnerability.py
```


# Accessing the router 

```
telnet 192.168.31.1
```

curl --insecure link_to_snapshot > /tmp/sysupgrade.bin

Make sure is snapshot image and not initramfs