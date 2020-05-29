# Topology

Firstly, you need to know how to build your network topology. There are three type of topology components:
* Hosts
* Switches
* Links

Now let's consider each of them in more detail.

## Hosts 
Hosts in lora-vue are devices that produces traffic. They must be connected to switches with links, to be able to be a part of network. Hosts that available for network controller are green, unavailable hosts are red. You can select host in topology by clicking on it to see information about it in left side menu.

Left side menu contains information about host: it`s MAC address, IP and linked device. Also here you can open host terminal and run command. Any Unix command available, for example you can run ```ifconfig``` or ```ping``` and any device name (for example ```s1``` for Switch 1, or ```h1``` for Host 1) to ping it.

 

## Switches
## Links