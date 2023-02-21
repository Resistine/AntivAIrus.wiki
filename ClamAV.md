[ClamAV®](https://www.clamav.net/) is an open source (GPL2) email, web, and end-point anti-virus toolkit.

Tip: ClamAV is not a traditional anti-virus or endpoint security suite... see ["related products"](https://docs.clamav.net/#related-products) for more details.

## Install
`$ sudo apt install clamav-daemon clamav-unofficial-sigs clamtk` <br />
and eventually also clamav-docs and clamav-testfiles and packages for scanning emails as clamav-milter (sendmail), clamassassin (procmail) or claws-mail-clamd-plugin.

`$ sudo rpm TBA`

Although it is not generally recommended, you may want to install the official version, especially when the packaged version is outdated and it contains known CVEs [blog.clamav.net](https://blog.clamav.net).
Pre-compiled packages provided on [the clamav.net downloads page](https://www.clamav.net/downloads) have all external library dependencies statically compiled in.

`$ apt install -f clamav-1.*.deb` <br />
or  <br />
`$ rpm -Uvh clamav-1.*.rpm`

These installers likely differ from packages provided by other packaging tools in that **you will need to create and configure** the `freshclam.conf` and `clamd.conf` files.

You may also need to add a clamav service user account and 
[Add a service user account](https://docs.clamav.net/manual/Installing/Add-clamav-user.html#add-a-service-user-account)

$ passwd -l <username>

$ adjust the permissions on the database directory.


systemctl start clam??? - [](https://docs.clamav.net/manual/Installing/Add-clamav-user.html)
(https://pkgs.org/search/?q=clamav)

_"We hope to round out these sharp corners in the future and to make setup more convenient, but for now be advised that setup from one of these packages is a little bit more work than you may be used to"_ ... done :dancers:  

TBA: Resistine PPA

### The version 1.0.0+ consists of the following (not?)working executables:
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


