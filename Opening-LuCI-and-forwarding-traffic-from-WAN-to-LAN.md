First, I found very interesting [this video](https://www.youtube.com/watch?v=UvniZs8q3eU) to understand how firewalls and uptables work.

## Enabling Access to LuCI from Backhaul Network

In order to access LuCI from the backhaul network (through the WAN interface of the router) we need to set Input tule of Wan Zone on Firewall to `accept`. 

In `Network` > `Firewall`you should change it and see something like this:

![image](https://user-images.githubusercontent.com/42917235/219714170-9d797f61-59af-447e-ade7-16c238d42481.png)

## Enabling Traffic forwarding from Backhaul Network to other Local Networks

In order to let traffic flow from the backhaul network to the several local subnetworks in the community networks, we need to also enable forwarding from `wan` to `lan` zones, as shown in the picture below.

![image](https://user-images.githubusercontent.com/42917235/219714237-9c54295f-ef2e-4049-8115-094db45f5c22.png)
Finally, in the backhaul rotuer (`router-red-comunitaria` router in our case) is mandatory to set a static routing rule. 

Go to `Network` > `Routing` and add the necessary IPs.

![image](https://user-images.githubusercontent.com/42917235/219714237-9c54295f-ef2e-4049-8115-094db45f5c22.png)