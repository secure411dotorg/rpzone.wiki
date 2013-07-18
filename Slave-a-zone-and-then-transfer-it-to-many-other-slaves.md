***
#####Use Case:

You may subscribe to an external RPZone. The external source is the master for the zone, and you connect to it with one slave. 

Let's say you have 8 resolvers, thus you want to duplicate this zone to 7 more slaves. 

#####allow-transfer


#####also-notify

`zone dc-cidr {
...
also-notify {n.n.n.2; n.n.n.3; n.n.n.4; n.n.n.5; n.n.n.6; n.n.n.7; n.n.n.8;}; // List all your slaves here
...
}`

#####Test

Observe an update from the external master propagating to your slave and then out to your 7 additional slaves. 