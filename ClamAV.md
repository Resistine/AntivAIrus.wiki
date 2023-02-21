[ClamAV®](https://www.clamav.net/) is an open source (GPLv2) email, web, and end-point anti-virus toolkit.

Tip: ClamAV is not a traditional anti-virus or endpoint security suite... See ["related products"](https://docs.clamav.net/#related-products) for more details.

Pre-compiled packages provided on [the clamav.net downloads page](https://www.clamav.net/downloads) have all external library dependencies statically compiled in.

These installers likely differ from packages provided by other packaging tools in that you will need to create and configure the freshclam.conf and clamd.conf files. You may also need to add a clamav service user account and adjust the permissions on the database directory. We hope to round out these sharp corners in the future and to make setup more convenient, but for now be advised that setup from one of these packages is a little bit more work than you may be used to.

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

