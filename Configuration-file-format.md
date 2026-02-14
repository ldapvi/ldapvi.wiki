# Configuration file format

The are two ways to configure ldapvi. It has its own configuration files `~/.ldapvirc` (or `/etc/ldapvi.conf`) which support multiple configuration profiles and all of its custom options. Alternatively, it can fall back to `libldap`'s standard configuration files, `/etc/ldap.conf` and `~/.ldaprc`.

**Files and profiles.** On startup, ldapvi will first look for `~/.ldapvirc`, or `/etc/ldapvi.conf` if the former does not exist.

- If `--profile` *name* is specified at the command line, one of these configuration files must exist and it must contain the named profile. Otherwise ldapvi quits with an error.
- If no `--profile` was given, ldapvi looks for a profile called `default`. If no such profile can be found or the files do not exist, ldapvi falls back to `libldap` configuration files.
- By default, if a profile is used, it suppresses loading of the `libldap` configuration files `/etc/ldap.conf` and `~/.ldaprc`. If you want these files to take effect anyway, you can set `ldap-conf: yes` in the profile.

**Environment variables.** The choice of text editor is made using environment variables. `$VISUAL` and `$EDITOR` are looked up in this order. If neither is set, ldapvi falls back to `vi`.

**Profile syntax.** The configuration file has [ldapvi syntax](Syntax), except with header lines of the form `profile` *name*.

Every configuration file option corresponds to a command line parameter.

For the named command line parameters, the long name is used in the configuration. For details, refer to the documentation of each parameter: [`host`](Command-line-arguments#parameter-host) [`bind`](Command-line-arguments#parameter-bind) [`bind-dialog`](Command-line-arguments#parameter-bind-dialog) [`user`](Command-line-arguments#parameter-user) [`password`](Command-line-arguments#parameter-password) [`password-file`](Command-line-arguments#parameter-password-file) [`sasl-interactive`](Command-line-arguments#parameter-sasl-interactive) [`sasl-quiet`](Command-line-arguments#parameter-sasl-quiet) [`sasl-secprops`](Command-line-arguments#parameter-sasl-secprops) [`sasl-realm`](Command-line-arguments#parameter-sasl-realm) [`sasl-authcid`](Command-line-arguments#parameter-sasl-authcid) [`sasl-authzid`](Command-line-arguments#parameter-sasl-authzid) [`sasl-mech`](Command-line-arguments#parameter-sasl-mech) [`base`](Command-line-arguments#parameter-base) [`scope`](Command-line-arguments#parameter-scope) [`sort`](Command-line-arguments#parameter-sort) [`discover`](Command-line-arguments#parameter-discover) [`class`](Command-line-arguments#parameter-class) [`may`](Command-line-arguments#parameter-may) [`add`](Command-line-arguments#parameter-add) [`empty`](Command-line-arguments#parameter-empty) [`deref`](Command-line-arguments#parameter-deref) [`continue`](Command-line-arguments#parameter-continue) [`encoding`](Command-line-arguments#parameter-encoding) [`managedsait`](Command-line-arguments#parameter-managedsait) [`starttls`](Command-line-arguments#parameter-starttls) [`tls`](Command-line-arguments#parameter-tls) [`read`](Command-line-arguments#parameter-read) [`verbose`](Command-line-arguments#parameter-verbose) [`unpaged-help`](Command-line-arguments#parameter-unpaged-help) [`deleteoldrdn`](Command-line-arguments#parameter-deleteoldrdn) [`ldif`](Command-line-arguments#parameter-ldif) [`ldapvi`](Command-line-arguments#parameter-ldapvi) [`out`](Command-line-arguments#parameter-out) [`in`](Command-line-arguments#parameter-in) [`delete`](Command-line-arguments#parameter-delete) [`rename`](Command-line-arguments#parameter-rename) [`ldapsearch`](Command-line-arguments#parameter-ldapsearch) [`ldapmodify`](Command-line-arguments#parameter-ldapmodify) [`ldapdelete`](Command-line-arguments#parameter-ldapdelete) [`ldapmoddn`](Command-line-arguments#parameter-ldapmoddn)

The two unnamed kinds of command line arguments are the search filter and the list of attribute descriptions to be returned. The former is named ➙ `filter` in the configuration file. The latter are given as ➙ `ad`, one line each.

For boolean flags, given without a value at the command line, use `yes` as their value in the configuration file. (`no` is also allowed and has no effect.)

**Example.** With the following configuration file, ldapvi ignores `libldap` configuration, because a `default` profile is given.

- The default profile falls back to `libldap` configuration, but enables schema comments.
- `ldapvi -p otherhost` profile reads all entries from `otherhost`.
- `ldapvi -p adduser` will open a template for a new user entry to be filled in.
- `ldapvi -p root` will retrieve the root DSE with its operational attributes.

```
profile default
ldap-conf: yes
may: yes

profile otherhost
host: ldap://otherhost
discover: yes

profile adduser
host: ldap://localhost
base: uid=FILLMEIN,ou=passwd,dc=lichteblau,dc=com
class: person
class: posixAccount

profile root
host: ldap://localhost
base:
scope: base
filter: (objectclass=*)
ad: +
```
