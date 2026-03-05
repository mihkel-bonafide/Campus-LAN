This is a network with 5 departmental VLANs (and counting), 200 user endpoints, with L2 Etherchannel 
configured on the access-to-distribution trunks and L3 Etherchannel configured on the routed
distribution-to-core connections. This runs in parallel with wireless workstations and LWAPs running
WPA2 and 802.1x authentication.

Platform is Packet Tracer.

This network is an active work in progress - "vlan14isDONE.pkt" is the first saved file and has a 
collapsed core. There will be subsequent versions with a fully realized core and HSRP configured between 
the distribution and core switches. This is also prior to configuring port security and other device 
hardening best practices. 