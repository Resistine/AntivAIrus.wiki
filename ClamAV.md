 is an open source email, web, and end-point anti-virus toolkit.

[ClamAV®](https://www.clamav.net/) is an open source (GPLv2) anti-virus toolkit, designed especially for e-mail scanning on mail gateways. It provides a number of utilities including a flexible and scalable multi-threaded daemon, a command line scanner and advanced tool for automatic database updates. The core of the package is an anti-virus engine available in a form of shared library.

Tip: ClamAV is not a traditional anti-virus or endpoint security suite... See ["related products"](https://docs.clamav.net/#related-products) for more details.

The version 1.0.0+ consists of the following (not?)working executables:
* clamav-config
* clambc
* clamconf
* clamdscan <br />
    ERROR: Can't parse clamd configuration file /usr/local/etc/clamd.conf
    << /usr/local/etc/clamd.conf.sample
* clamdtop
* clamscan
* clamsubmit
* freshclam <br />
    ERROR: Can't open/parse the config file /usr/local/etc/freshclam.conf
    << /usr/local/etc/freshclam.conf.sample

* sigtool

TODO:
systemctl start clam??? - nothing :dagger: 


