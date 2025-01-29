## Zabbix installation using docker

Run the docker-compose that suits you better: https://github.com/zabbix/zabbix-docker.git. In our case, running the ubuntu-mysql version.

Video reference:
* [Zabbix - Open Source, Self Hosted Server, Network, and Device monitoring system with power!](https://www.youtube.com/watch?v=ec2G1PeLS5k)

## Add hosts to Zabbix

### Add OpenWrt Network Devices

Monitoring OpenWrt devices and Linux Servers and apply discovery rules, so zabbix discovers network equipment automatically:

Video reference:
* [Zabbix - Monitoring and Alerting with @AwesomeOpenSource](https://www.youtube.com/channel/UCwFpzG5MK5Shg_ncAhrgr9g)

Steps:
1. Go to **Monitoring** -> **Hosts** -> **Create host** and complete the details. As host, we can choose IP or DNS (we use both for convenience). The **Host groups** router was created previously in order to have all the routers together. Add Agent in Interfaces. 

![Zabbix1](https://github.com/user-attachments/assets/c87e8965-8933-49ea-9185-3d58ccc548de)

2. Then execute the following command:
    ```bash
    sed -i -E "s/^Server=127.0.0.1/Server=192.168.10.0\/24/" /etc/zabbix_agentd.conf
    ```
3. Finally, restart the server with:
    ```bash
    /etc/init.d/zabbix_agentd restart
    ```
### Add an Antenna to the Server

To add an Antenna to the server, we do the same but we add an SNMP instead of an Agent in Interfaces.

### Add Servers that host Docker containers

Requisites:

* Install `zabbix-agent2` ([Download page](https://www.zabbix.com/download?zabbix=6.4&os_distribution=alma_linux&os_version=9&components=agent_2&db=&ws=))
* Download `zabbix_get` in the zabbix repository with `apt install zabbix_get`

Video Reference:
* [Simple Docker Container Monitoring With ZABBIX](https://www.youtube.com/watch?v=QNdsWp_X9-c)

TL;DR:
* Add `Server` conf in `/etc/zabbix/zabbix_agent2.conf`
* Check logs in `tail -f /var/log/zabbix/zabbix_agent2.log`
* Add the `zabbix` user to the docker group with `gpasswd -a zabbix docker`
* Test that docker information can be accessed through the Docker API with: `zabbix_get -s 192.168.10.4 -k docker.info`

## Synchronize Notifications with Telegram

Vide refernece:
* [How to configure Zabbix 6.2 to send alert notification to Telegram @HelpTECH-KH](https://www.youtube.com/watch?v=a5tW1N_RHyE&t=339s)

Steps
1. We create a **Xat** with **FatherBot**.
2. We enable Telegram:
    - Go to **Alerts** -> **Media Types** -> **Telegram** and fill the parameters **To** and **Token** of your Xat.
    - Then, click **Enable** next to Telegram. 

![Telegram1](https://github.com/user-attachments/assets/cca0a240-5e9b-4f3b-85e9-0b031c47af7d)

3. Add media to **Admin**:
    - Go to **Users** -> **Users** -> **Admin** -> **Media** -> **Add** and fill in **Send to** with your Xat.

![Telegram2](https://github.com/user-attachments/assets/e3676928-43df-4279-8b93-c4b042b40719)


4. Add actions:
    - Go to **Alerts** -> **Actions** -> **Trigger Actions** -> **Report problems to Zabbix administrators** -> **Operations**.
    - Add Operations and add Recovery Operations.

![Telegram5](https://github.com/user-attachments/assets/b158be4a-6ac5-477c-9ce8-cef5308a01f0)

## Upgrades to Telegram Notifications

### Modify the message Template
We have a default message but we can modify it and adjust it to our necessities by going to **Alerts** -> **Media Types** -> **Telegram** -> **Message Tempaltes** and edit the **Problem** and **Problem recovery** templates. We also can remove the messages we do not want.

<img width="417" alt="image" src="https://github.com/user-attachments/assets/60078b26-0765-40f6-810c-2976bb386097" />

