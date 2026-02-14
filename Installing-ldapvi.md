# Installing ldapvi

ldapvi uses autoconf and should be rather easy to install.

It used to work on Linux, Solaris, FreeBSD, IRIX, and Cygwin for me and seems to work on MacOS X and NetBSD for others. Current versions are only really tested on Linux though, so please send a bug report if a port is broken.

```
$ ./configure && make
# make install
```

**Prerequisites.**

- Recent OpenLDAP client library (>= 2.2 preferred, 2.1 tolerated)
- glib-2.0
- popt
- curses
- GNU make
- OpenSSL or GnuTLS, choose using `./configure --with-libcrypto`
- GNU readline
- Build dependency: Cyrus SASL. SASL support is disabled in ldapvi if Cyrus SASL headers cannot be found at compilation time. (Whether libldap was compiled with SASL support is only relevant at run time.)

Note that binaries compiled for libldap 2.1 will crash when ran with libldap 2.2.

The choice of GnuTLS over OpenSSL affects only the use of hashing routines for the `userPassword` convenience encodings md5, smd5, sha, and ssha. GnuTLS support is offered because, according to Debian, OpenSSL is not GPL compatible.
