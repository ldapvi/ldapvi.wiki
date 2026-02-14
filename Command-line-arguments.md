# Command line arguments

Normal `ldapvi` invocations look similar to `ldapsearch`(1), taking an optional search filter and zero or more attribute descriptions as unnamed arguments.

```
ldapvi [OPTION]... [FILTER] [AD]...
```

In addition, ldapvi can also simulate behaviour of other LDAP command line tools, e.g. as an interactive substitute for ldapmodify or even for a simple non-interactive usage. See below under [command line tool compatibility](#arguments-tools).

**Index of options.**

| Short | Long | Description |
|-------|------|-------------|
| `-h` | `--host` | [LDAP server to connect to](#parameter-host) |
|  | `--bind` | [Disable or enable SASL](#parameter-bind) |
|  | `--bind-dialog` | [Interactive login dialog](#parameter-bind-dialog) |
| `-D` | `--user` | [User to bind as (simple bind)](#parameter-user) |
| `-w` | `--password` | [User's password](#parameter-password) |
| `-y` | `--password-file` | [File containing user's password](#parameter-password-file) |
| `-I` | `--sasl-interactive` | [Use SASL Interactive mode](#parameter-sasl-interactive) |
| `-Q` | `--sasl-quiet` | [Use SASL Quiet mode](#parameter-sasl-quiet) |
| `-O` | `--sasl-secprops` | [SASL security properties](#parameter-sasl-secprops) |
| `-R` | `--sasl-realm` | [SASL realm](#parameter-sasl-realm) |
| `-U` | `--sasl-authcid` | [SASL authentication identity](#parameter-sasl-authcid) |
| `-X` | `--sasl-authzid` | [SASL authorization identity](#parameter-sasl-authzid) |
| `-Y` | `--sasl-mech` | [SASL mechanism](#parameter-sasl-mech) |
| `-b` | `--base` | [Search base](#parameter-base) |
| `-s` | `--scope` | [Search scope](#parameter-scope) |
| `-S` | `--sort` | [Search control](#parameter-sort) |
| `-d` | `--discover` | [Auto-detect naming contexts](#parameter-discover) |
| `-o` | `--class` | [Class to add](#parameter-class) |
| `-m` | `--may` | [Show schema comments.](#parameter-may) |
|  | `--add` | [Treat attrval records as new entries to add.](#parameter-add) |
| `-A` | `--empty` | [Start with empty file](#parameter-empty) |
| `-a` | `--deref` | [Alias dereferencing mode](#parameter-deref) |
|  | `--config` | [Print parameters in ldap.conf syntax](#parameter-config) |
| `-c` | `--continue` | [Ignore LDAP errors and continue](#parameter-continue) |
|  | `--encoding` | [The encoding to allow](#parameter-encoding) |
| `-M` | `--managedsait` | [manageDsaIT control](#parameter-managedsait) |
| `-Z` | `--starttls` | [Require startTLS.](#parameter-starttls) |
|  | `--tls` | [Level of TLS strictness](#parameter-tls) |
|  | `--read` | [Read this entry](#parameter-read) |
| `-v` | `--verbose` | [Note every update](#parameter-verbose) |
| `-H` | `--help` | [Print usage information](#parameter-help) |
|  | `--unpaged-help` | [Disable pager for --help](#parameter-unpaged-help) |
|  | `--deleteoldrdn` | [Delete the old RDN](#parameter-deleteoldrdn) |
|  | `--ldif` | [Use LDIF syntax internally](#parameter-ldif) |
|  | `--ldapvi` | [Use ldapvi syntax externally](#parameter-ldapvi) |
|  | `--out` | [Print entries](#parameter-out) |
|  | `--in` | [Load change records](#parameter-in) |
|  | `--delete` | [Edit a delete record](#parameter-delete) |
|  | `--rename` | [Edit a rename record](#parameter-rename) |
|  | `--ldapsearch` | [Print entries noninteractively](#parameter-ldapsearch) |
|  | `--ldapmodify` | [Apply change records noninteractively](#parameter-ldapmodify) |
|  | `--ldapdelete` | [Delete an entry noninteractively](#parameter-ldapdelete) |
|  | `--ldapmoddn` | [Rename an entry noninteractively](#parameter-ldapmoddn) |

### <a name="arguments-connection"></a>Connection parameters

The `host` option specifies the LDAP server to connect to. It is required for startup (unless specified in a configuration file).

<a name="parameter-host"></a>

#### `-h` / `--host` *hostname*

LDAP server to connect to

Three styles of host name are recognized.

- A domain name.
- `ldap://hostname[:port]`
- `ldaps://hostname[:port]`

To specify a port number or tunnelling through SSL, the URL form must be used.

### <a name="arguments-authentication"></a>Authentication

Note that you can also bind to the server interactively after performing the search using [the `b` command](Interactive-usage#key-b).

<a name="parameter-bind"></a>

#### `--bind` *simple|sasl*

Disable or enable SASL

Initially, ldapvi defaults to simple authentication. If any SASL parameter is given, the mode is set to `sasl`. Conversely, [`-D`](#parameter-user) sets it to `simple`.

This parameter sets it explicitly.

<a name="parameter-bind-dialog"></a>

#### `--bind-dialog` *never|auto|always*

Interactive login dialog

This option controls whether ldapvi will ask for authentication parameters interactively.

The default is `auto`, which means that simple binds will be done interactively if a user name is provided but no password, and similarly for SASL.

`always` forces display of a login dialog even if defaults are known. `never` skips the login dialog completely.

Note that this option has effect only for the initial bind operation. In the main loop, all binds are done interactively.

See also: [`-Q`](#parameter-sasl-quiet) and [`-I`](#parameter-sasl-interactive).

<a name="parameter-user"></a>

#### `-D` / `--user` *dn|filter*

User to bind as (simple bind)

The user name can be specified as a distinguished name

```
uid=foo,ou=bar,dc=acme,dc=com
```

or as a search filter

```
(uid=foo)
```

Note the use of parenthesis, which can be omitted from search filters usually but are required here. For this searching bind to work, your client library must be configured with appropriate default search parameters.

Exactly one entry must match.

<a name="parameter-password"></a>

#### `-w` / `--password` *secret*

User's password

Beware that passwords in a simple bind are transmitted in clear text unless the connection is encrypted through SSL. This option is valid for both simple authorization and SASL.

<a name="parameter-password-file"></a>

#### `-y` / `--password-file` *filename*

File containing user's password

Beware that passwords in a simple bind are transmitted in clear text unless the connection is encrypted through SSL. This option is valid for both simple authorization and SASL.

**SASL authentication.** If any of the SASL arguments is specified, ldapvi uses SASL by default.

If you are unsure which SASL parameters to try for your server, start with `-Y DIGEST-MD5 -U *username*`.

<a name="parameter-sasl-interactive"></a>

#### `-I` / `--sasl-interactive`

Use SASL Interactive mode

Always ask for SASL parameters interactively. This option is an alias for [`--bind-dialog always`](#parameter-bind-dialog) and [`--bind sasl`](#parameter-bind).

<a name="parameter-sasl-quiet"></a>

#### `-Q` / `--sasl-quiet`

Use SASL Quiet mode

Never ask for SASL parameters interactively at all. This option is an alias for [`--bind-dialog never`](#parameter-bind-dialog) and [`--bind sasl`](#parameter-bind).

<a name="parameter-sasl-secprops"></a>

#### `-O` / `--sasl-secprops` *properties*

SASL security properties

OpenLDAP's [slapd.conf](http://www.lichteblau.com/ldapvi/slapd.conf.5.txt)(5) manual page has some information on these (search for sasl-secprops).

<a name="parameter-sasl-realm"></a>

#### `-R` / `--sasl-realm` *realm*

SASL realm

The [SASL realm](http://www.lichteblau.com/ldapvi/cyrus-sasl/sysadmin.html#realms) [Cyrus SASL documentation].

<a name="parameter-sasl-authcid"></a>

#### `-U` / `--sasl-authcid` *username*

SASL authentication identity

The [authentication ID](http://www.lichteblau.com/ldapvi/cyrus-sasl/sysadmin.html#authid) [Cyrus SASL documentation]. (Basically, your username.)

<a name="parameter-sasl-authzid"></a>

#### `-X` / `--sasl-authzid` *u:username|dn:dn*

SASL authorization identity

The [authorization ID](http://www.lichteblau.com/ldapvi/cyrus-sasl/sysadmin.html#authid) [Cyrus SASL documentation]. (See [SASL Proxy Authorization](http://www.openldap.org/doc/admin/sasl.html#SASL%20Proxy%20Authorization) [openldap.org] in the OpenLDAP Administrator's Guide.)

<a name="parameter-sasl-mech"></a>

#### `-Y` / `--sasl-mech` *mechanism*

SASL mechanism

The SASL mechanism to use. Possible values depend on the server, but `DIGEST-MD5` support is mandated by RFC 2829 for all servers using passwords.

### <a name="arguments-search"></a>Search parameters

Where and how to look for entries.

<a name="parameter-base"></a>

#### `-b` / `--base` *dn*

Search base

The entry at which to start the search. Conflicts with [`--discover`](#parameter-discover).

<a name="parameter-scope"></a>

#### `-s` / `--scope` base|one|sub

Search scope

- `base`: Retrieve at most the entry at `base`.
- `one`: Search for entries exactly one level below `base`.
- `sub`: Search the entire subtree starting at `base`.

<a name="parameter-sort"></a>

#### `-S` / `--sort` *keys*

Search control

Use the search control to instruct the server to sort results on *keys*. ldapvi will fail if the server does not support the control. Unfortunately, few servers do.

### <a name="arguments-handy"></a>Handy parameters

<a name="parameter-discover"></a>

#### `-d` / `--discover`

Auto-detect naming contexts

With this option, ldapvi will first read the root DSE, then repeat the search for each naming context found and present the concatenation of all search results. Conflicts with [`--base`](#parameter-base).

With [`--config`](#parameter-config), show a `BASE` configuration line for each context.

<a name="parameter-class"></a>

#### `-o` / `--class` *objectClass*

Class to add

Read the server's schema for the specified objectclass to find out which attributes an entry of this class must have and can have. Then open the editor with an entry template containing one line for each such attribute the user needs to fill out. Optional attributes are included as comments. The option can be repeated to include additional, *auxiliary* classes.

A distinguished name for the entry template can be specified using [`--base`](#parameter-base).

<a name="parameter-may"></a>

#### `-m` / `--may`

Show schema comments.

Show schema comments for existing entries. Specificially, show optional attributes as comments, if not present.

### <a name="arguments-misc"></a>Miscellaneous options

<a name="parameter-add"></a>

#### `--add`

Treat attrval records as new entries to add.

This option applies only to the [`--in`](#parameter-in)/[`--ldapmodify`](#parameter-ldapmodify) mode:

Add new entries (default would be to replace existing attributes).

<a name="parameter-empty"></a>

#### `-A` / `--empty`

Start with empty file

Do not search, start with an empty file instead. This is the little brother of the [`--class` parameter](#parameter-class), which is more interesting for the original use case of this option, adding new entries.

However, it is still useful because allows the interactive entry of `delete`, `modify`, or `rename` changerecords.

<a name="parameter-deref"></a>

#### `-a` / `--deref` never|searching|finding|always

Alias dereferencing mode

Default is `never`.

<a name="parameter-config"></a>

#### `--config`

Print parameters in ldap.conf syntax

Print a configuration file in standard `ldap.conf` syntax which reflects current command line arguments. The file is written to standard output. Use this option to create an initial configuration file after experimenting with search parameters. Useful in conjunction with [`--discover`](#parameter-discover).

<a name="parameter-continue"></a>

#### `-c` / `--continue`

Ignore LDAP errors and continue

When LDAP errors occur while applying changes, print the messages but continue processing. This mode can also be specified interactively using the 'Y' key.

<a name="parameter-encoding"></a>

#### `--encoding` ASCII|UTF-8|binary

The encoding to allow

This option controls how ldapvi deals with non-ASCII bytes in attribute values.

- `ASCII`: If an attribute value contains any non-ASCII character, use Base 64 encoding for this value
- `UTF-8`: Use auto-detection. If an attribute value parses as correct UTF-8, pass it through to the file or terminal unchanged. Otherwise, fall back to Base 64. Mark the file's encoding as UTF-8 for Emacs and VIM.
- `binary`: Do not inspect attribute values at all, let arbitrary data through, including zero bytes. Do not use Base 64.

The default is `UTF-8`.

<a name="parameter-managedsait"></a>

#### `-M` / `--managedsait`

manageDsaIT control

Use this option to edit referral entries.

<a name="parameter-starttls"></a>

#### `-Z` / `--starttls`

Require startTLS.

After opening an unencrypted LDAP connection, use startTLS to enable SSL. (This is an alternative to LDAP connections tunnelled through SSL, specified using `ldaps://` URLs.)

<a name="parameter-tls"></a>

#### `--tls` never|allow|try|strict

Level of TLS strictness

This option controls the level of certificate checking strictness. Default is `try`. fixme: If anyone has a concise description of what these values mean rather than the wishy-washy explanations I can find right now, please tell. Thanks.

(Basically, if you want to use SSL but your certificate is self-signed, you might want to experiment with something less than `try`.)

<a name="parameter-read"></a>

#### `--read` *DN*

Read this entry

A rather trivial option. It means the same as:

```
-b DN -s base '(objectclass=*)' + *
```

<a name="parameter-verbose"></a>

#### `-v` / `--verbose`

Note every update

Print the distinguished name of every entry as it is being processed.

<a name="parameter-help"></a>

#### `-H` / `--help`

Print usage information

Print help on command line arguments.

<a name="parameter-unpaged-help"></a>

#### `--unpaged-help`

Disable pager for --help

Disable the use of a pager for [`--help`](#parameter-help).

<a name="parameter-deleteoldrdn"></a>

#### `--deleteoldrdn`

Delete the old RDN

When changing the relative distinguished name to a new attribute value, delete the old attribute value instead of keeping it.

This option applies only to the [`--rename`](#parameter-rename) mode.

<a name="parameter-ldif"></a>

#### `--ldif`

Use LDIF syntax internally

Use standard LDIF syntax in the editor. The default is to use ldapvi syntax.

<a name="parameter-ldapvi"></a>

#### `--ldapvi`

Use ldapvi syntax externally

Use ldapvi syntax when reading and writing files. The default is to use LDIF syntax.

### <a name="arguments-tools"></a>Command line tool compatibility

ldapvi invocation modes inspired by LDAP command line tools: <a name="parameter-out"></a><a name="parameter-in"></a><a name="parameter-delete"></a><a name="parameter-rename"></a>

- `ldapvi --out [OPTION]... [FILTER] [AD]...` -- Print LDIF, similar to ldapsearch
- `ldapvi --in [OPTION]... [FILENAME]` -- Load LDIF change records, similar to ldapmodify
- `ldapvi --delete [OPTION]... DN...` -- Edit delete records, similar to ldapdelete
- `ldapvi --rename [OPTION]... DN1 DN2` -- Edit rename records, similar to ldapmodrdn

All of these are more verbose and interactive than the standard command line tools. There are additional aliases for closer compatibility: <a name="parameter-ldapsearch"></a><a name="parameter-ldapmodify"></a><a name="parameter-ldapdelete"></a><a name="parameter-ldapmoddn"></a>

- `--ldapsearch` -- Short for `--quiet --out`
- `--ldapmodify` -- Short for `--noninteractive --in`
- `--ldapdelete` -- Short for `--noninteractive --delete`
- `--ldapmoddn` -- Short for `--noninteractive --rename`

Please keep in mind that all these invocation modes are only meant to imitate LDAP command line tools *as far as possible* while still working within the design of ldapvi. An option-by-option emulation of the OpenLDAP command line tools is *not* a goal, and minor differences in look and feel are to be expected.

**Format conversion.**

- `ldapvi --in | cat` -- Convert LDIF on stdin to ldapvi format on stdout
- `ldapvi --in --ldif --ldapvi | cat` -- Convert ldapvi format on stdin to LDIF on stdout
