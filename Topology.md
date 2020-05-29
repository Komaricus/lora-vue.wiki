# Topology

Firstly, you need to know how to build your network topology. There are three type of topology components:
* Hosts
* Switches
* Links

Now let's consider each of them in more detail.

## Hosts 
Hosts in lora-vue are devices that produces traffic. They must be connected to switches with links, to be able for network devices. Hosts that available for network controller are green, unavailable hosts are red. You can select host in topology by clicking on it to see information about it in left side menu. Selected host is blue.

Left side menu contains information about host: it`s MAC address, IP and linked device. Also here you can open host terminal and run command. Any Unix command available, for example you can run ifconfig or ping and any device name (for example s1 for Switch 1, or h1 for Host 1) to ping it.

## Switches
Switches are devices that move traffic through the network. They also must be connected via links to be able for network devices. Switches coloring are same as hosts. 

In addition to information about switch, side left menu for switches includes several charts and ports list. You can also run commands for switches with terminal.

## Links
Links in lora-vue are connections between devices: hosts and switches. Links can also be selected to watch their info or to navigate to devices. There are certain rules that links should follow, they will be discussed on the next page.

## Conclusion
That`s it! Now you know what topologies are made of in lora-vue 😎