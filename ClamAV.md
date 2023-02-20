[ClamAV®](https://www.clamav.net/) is an open source (GPLv2) email, web, and end-point anti-virus toolkit.

Tip: ClamAV is not a traditional anti-virus or endpoint security suite... See ["related products"](https://docs.clamav.net/#related-products) for more details.

The version 1.0.0+ consists of the following (not?)working executables:
* clamav-config
* clambc
* clamconf
* clamdscan <br />
    ERROR: Can't parse clamd configuration file /usr/local/etc/clamd.conf
    << /usr/local/etc/clamd.conf.sample (https://pkgs.org/search/?q=clamav)
* clamdtop
* clamscan <br />
    LibClamAV Error: cl_load(): No such file or directory: /usr/local/share/clamav
* clamsubmit
* freshclam <br />
    ERROR: Can't open/parse the config file /usr/local/etc/freshclam.conf
    << /usr/local/etc/freshclam.conf.sample (https://pkgs.org/search/?q=freshclam)

* sigtool

TODO:
systemctl start clam??? - nothing :dagger: 

