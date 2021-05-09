Sometimes software works in mysterious ways. These are things I have observed and was not able/willing to solve/figure out:

* hostname in NXOS is changed while OK => no idemptency. Text is identical.
* loopback interfaces in the config have a capital L, but putting that in the template creates an error. Lower case works fine.
* no aux ports on NX-OS and IOSXRv, aux port config on ios fails although config is identical to sh run
