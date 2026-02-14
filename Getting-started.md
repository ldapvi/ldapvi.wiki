# Getting started

The quickest way to try ldapvi is using this:

```
$ ldapvi -d --host HOSTNAME
```

**Explanation.** This will bind anonymously to `hostname`, read all entries the server has and open them in the editor.

`--host` is the one option you really need to give. It can be one of:

- A domain name.
- `ldap://hostname[:port]`
- `ldaps://hostname[:port]`

`-d` is short for `--discover` and lets ldapvi search all of the server's naming contexts. Without `-d`, you would have had to specify the base DN yourself using `--base`, and you know how inconvenient those LDAP DNs are to type.

**Using a configuration file.** As easy as that was, you might want to put the hostname and other search options like the precise base DN to use into a configuration file.

To do that, you might like

```
$ ldapvi --config --discover --host HOSTNAME
```

This will ask the server for its naming contexts and print sample contents for `~/.ldaprc` (or `/etc/ldap.conf`).

(Note that ldapvi also has its own [configuration file format](Configuration-file-format) which supports multiple configuration profiles and all of its options.)

```
# ldap.conf(5)
# edit this as needed and paste into ~/.ldaprc

# server name
# (for parameterless operation, make sure to include at least this line)
HOST localhost

# default search base

### multiple namingcontexts found (uncomment one of these lines):
#BASE dc=lichteblau,dc=com
#BASE dc=acme,dc=com

# user to bind as
#BINDDN <dn>

# search parameters (uncomment as needed)
#DEREF never
#SIZELIMIT 0
#TIMELIMIT 0
```

Adjust to taste.
