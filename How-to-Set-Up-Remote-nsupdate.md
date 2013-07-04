On any machine with BIND:

``` dnssec-keygen -a HMAC-MD5 -b 512 -n HOST name-of-your-zone-here```

The word HOST is literal; do not replace it with something else. Your zone name might be something like hits-yourcompanyname. It does not need to be a resolvable domain name. It does need to match the name of the zone you will be updating with nsupdate.

```ls -lthr``` will show you that two new files have been created ending in .key and .private, including the name of your zone within the file name and some other identifiers.

Copy these two files to both the machine with BIND that you plan to send updates to, and the machine(s) with nsupdate that you plan to send updates from. ( This may be wrong; I will check with the authors and clarify this. )

