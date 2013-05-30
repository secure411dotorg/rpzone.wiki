###Choosing a name for your zone

We recommend you pick a unique name for your zone and one that does not identify you personally in case you decide to share your zone. In the example below, the zone name is shown as "replace-this". The intent is to discourage the use of a common default zone name.

###Add your zone to your BIND configuration

vi /etc/bind/named.rpzones

Add a block for your zone such as:

```
zone "replace-this" {
        type master;
        file "/opt/rpz-deliverables/replace-this.db";
        allow-query { superadmin; ixfr_slaves; myresolvers; mytrustedfriends; };
        allow-transfer { superadmin; ixfr_slaves; myresolvers; mytrustedfriends; };
        allow-update{localhost;};
    };
```

vi /etc/bind/named.conf.local

Add a line within the response-policy clause for your new zone such as:

`
zone "replace-this" policy GIVEN;
`

###Initialize your zone file

**Steps:**

#1. Format initial hosts or CIDRs as a zone file

#2. Trial validation of your formatted zone file

#3. Restart BIND to load your new zone

#4. Check logs for errors or success messages

#5. Test queries


###Use nsupdate to add and remove records

[details and link to helper scripts]