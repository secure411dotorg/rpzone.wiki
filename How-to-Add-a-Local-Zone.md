###Local IP/CIDR based zone

*Choosing a name for your zone*

We recommend you pick a unique name for your zone and one that does not identify you personally in case you decide to share your zone.

*Add your zone to your BIND configuration*

vi /etc/bind/named.rpzones

Add a block for your zone such as:
[conf block here]

vi /etc/bind/named.conf.local

Add a line within the response-policy clause for your new zone such as:
[conf block here]

*Initialize your zone file*

[details how]

*Use nsupdate to add and remove records*

[details and link to helper scripts]