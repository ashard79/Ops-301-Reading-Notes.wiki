### Routing

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

The Not Attached mode is used for this.

***


2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?

 The NAT Network would be used to run a server on a VM, that can become accessible from a LAN.

***

3. What are the three options of promiscuous mode and what does each do?

Deny - Which is set by default, Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM.

Allow VM's - All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.

Allow All - With this mode there are no restrictions. all incoming and outgoing traffic is seen by the VM network adapter.


***


4. What is Port Forwarding?
 
Port forwarding is used to configure access from the host machine and other hosts of the same physical network to the services running on the guest OS inside the VM. 