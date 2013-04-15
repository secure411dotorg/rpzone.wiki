FIXME explain usage of commands for zone maintenance
including:

***
dumpdb

The zonename.db files may be in a binary format or a non-flat text format. This command:

rndc dumpdb -zones

will create a file called named_dump.db which is in a flat text file format. 

***

###freeze

###unfreeze

###dump

* when bind9 restart is required

* when rndc reconfig is required

* forcing an IXFR now

* what to look for in logs

* testing

* [How to fix rndc errors](http://ubuntuforums.org/showthread.php?t=1543750)

* [BIND docs](https://www.isc.org/software/bind/documentation)

* [zytrax masters](http://www.zytrax.com/books/dns/ch7/zone.html#masters) FIXME find in BIND docs

* [zytrax update policy](http://www.zytrax.com/books/dns/ch7/xfer.html) FIXME find in BIND docs

* [man nsupdate](http://linux.die.net/man/1/nsupdate)