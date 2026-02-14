# ldapvi syntax

*ldapvi syntax* is somewhat LDIF-like, but not the same as standard LDIF. This chapter includes examples explaining the difference between the two formats. (A precise, technical definition of ldapvi syntax is given in the [next section](#bnf).)

➙ In **interactive editing**, the default is **ldapvi syntax**, explained below, unless overridden using [`--ldif`](Command-line-arguments#parameter-ldif).

➙ For external **input and output** (see [`--in`](Command-line-arguments#parameter-in), [`--out`](Command-line-arguments#parameter-out)), the default is **standard LDIF** syntax, unless overridden using [`--ldapvi`](Command-line-arguments#parameter-ldapvi).

### <a name="syntax-basics"></a>Basics

Comments are lines starting with a sharpsign:

```
# like this
```

They are allowed both between entries and in the middle of entries (but not in the middle of an attribute value).

Empty lines are used to separate entries:

```
0 dc=lichteblau,dc=com
# don't touch the number!
objectClass: top
objectClass: dcObject
objectClass: organization
o: lichteblau
dc: lichteblau

# more than one empty line would be OK here, too
add cn=admin,dc=lichteblau,dc=com
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: admin
description: LDAP administrator
```

So far this looks pretty much like LDIF, except for the record *key* that appears instead of the `dn:` LDIF uses to start an entry.

- Numbers as keys reference entries read from the server. ldapvi uses them to find the original entry when comparing your changed file with its unchanged copy.
- Special key `add` is used for new entries that are to be added to the tree. Except for not having a number key, its syntax is the same as for normal entries.
- In addition, there are special keys for *change records*: `rename`, `delete`, and `modify`. Change records have special syntax and are [explained below](#syntax-changerecords) in detail.

First though, more on low-level syntax issues.

### <a name="syntax-encodings"></a>Value encodings

All non-empty, non-comment "lines" have the same base syntax: A left-hand and a right-hand side, separated by an optional encoding marker and a space. (Depending on the encoding used, a such a logical line may include newline characters.)

The syntax of the right-hand side depends on the encoding marker. For simple ASCII text without special characters, there are multiple valid encodings that can be used.

This includes the first line of a record with the distinguished name, its base syntax is the same as for the attribute lines. For traditional reasons, ldapvi prints this line without a colon, but that is not a requirement:

```
# rather than writing this:
add cn=admin,dc=lichteblau,dc=com

# we could have included a colon:
add: cn=admin,dc=lichteblau,dc=com

# or actually, this:
add:; cn=admin,dc=lichteblau,dc=com
```

Or, vice versa, we could have omitted the colon from those attribute values. ldapvi prints it only so that entries looks for familiar to eyes used to LDIF.

Value encodings are:

- `ad: value`: LDIF-compatible
- `ad:: value`: Base 64
- `ad value`: backslashed (short form)
- `ad:; value`: backslashed (long form)
- `ad:*n* value`: binary
- `ad:< value`: input from file
- `ad:crypt value`: userPassword {CRYPT}-hash
- `ad:cryptmd5 value`: userPassword {CRYPT}-hash
- `ad:md5 value`: userPassword {MD5}-hash
- `ad:smd5 value`: userPassword {SMD5}-hash
- `ad:sha value`: userPassword {SHA}-hash
- `ad:ssha value`: userPassword {SSHA}-hash

**LDIF-compatible encoding.** Lines with just a colon and a space are parsed according to normal LDIF rules. Values must be ASCII-only and must not contain zero bytes, LF, or CR. In addition, they must not start with a space, a colon, or a less-than sign.

This encoding allows LDIF-style line folding: If a line ends, and the first character of the next line, if any, is a space, the nextline and the space are elided and parsing continues on the next line.

Note: The language for attribute value lines described above is the common subset of LDIF's attrval-spec and the actual syntax accepted by ldapvi for this value encoding. ldapvi will only ever print out values in this encoding if they follow these rules and hence are valid LDIF, but is more liberal in parsing them. It accepts space, colon, or less-than sign as the first character. It can allow them without ambiguity because, in contrast to LDIF, it does not ignore an arbitrary number of space characters after the colon.

Examples of valid LDIF values:

```
# normally, one would write:
objectClass: posixAccount

# but with line folding, the same value can be broken into two lines:
objectClass: posix
 Account

# in contrast to ldapvi backslashed format, this encoding does not
# interpret backslashes specially at all:
cn: this is a value containing a backslash\
 but no newline
```

Examples of attribute values not representable in LDIF-compatible encoding:

```
# must not start with '<':
# [accepted by ldapvi but not LDIF]
document: <?xml version="1.0" encoding="UTF-8"><foo/>

# cannot start with a space:
# [LDIF would ignore the space]
foo:  ...

# must not start with a colon:
# [accepted by ldapvi but not LDIF]
foo: ::::::::

# must not contain non-ASCII bytes:
surname: Müller

# cannot represent newlines:
mail: From david@lichteblau.com Mon Apr  1 00:11:22 2006
Return-path: <david@lichteblau.com>
Envelope-to: lists@mail.askja.de
```

**Base 64 encoding.** Base 64 can be used just as in LDIF.

```
# This is what the XML from above looks like in strict LDIF:
document:: PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPjxmb28vPg==
```

**ldapvi backslashed encoding.** This is the format ldapvi falls back to if a value cannot be represented in LDIF-compatible encoding without resorting to Base 64. Any character is valid in this encoding, except for two characters with a special meaning:

- newline terminates the value unless escaped with a backslash
- backslash escapes the following character

Examples of valid backslashed attributes:

```
# any funny characters are OK
document:; <?xml version="1.0" encoding="UTF-8">
foo:;  ...
foo:; ::::::::
surname:; Müller

# backslash escapes newline
mail:; From david@lichteblau.com Mon Apr  1 00:11:22 2006\
Return-path: <david@lichteblau.com>\
Envelope-to: lists@mail.askja.de

# No LDIF line folding, however, so this value contains a space:
cn:; David\
 Lichteblau
```

Counter-example:

```
# Parsable first line, followed by garbage on the second:
cn:; David
 Lichteblau
```

Finally, in most situations `:;` can be omitted, leaving just a space between the left-hand and right-hand side of the line. The only exception is a line with an empty left-hand side, which occurs in [modify records](#syntax-changerecords).

```
foo:; bar
# is the same as:
foo bar
```

**Binary encoding.** Decimal numbers are valid as encoding markers and specify the number of bytes to read after the separating space. No special characters exist in this syntax. This encoding is not meant for interactive use, but for the sake of completeness, here is an example:

```
# This entry has two attributes, givenname and cn:
add cn=admin,ou=passwd,dc=blubba
givenname:5 Davidcn: admin
```

**File inclusion.** The less-than sign tells LDAP to read the contents of another file and use them as the attribute value. This is another LDIF compatibility feature.

```
# oops
add cn=haxor,ou=passwd,dc=blubba
comment:< file:///etc/passwd
```

**userPassword encodings.** The encodings crypt, cryptmd5, md5, smd5, sha, and ssha are designed for the `userPassword` attribute. ldapvi takes the right-hand side as the password, hashes it, and prepends `{ENCODING}` as appropriate.

```
userPassword:crypt foo
# ...could result in:
userPassword: {CRYPT}KgJTUDs14z57Q
# ...or:
userPassword: {CRYPT}UoILyHlM1bPYU

# cryptmd5 gives $1$ notation
userPassword:cryptmd5 foo
userPassword: {CRYPT}$1$iKeAY9mQ$vmo/m/6EoDqRuVtjSqLPr0

# while the other encodings prepend the marker of the same name:
userPassword:md5 foo
userPassword: {MD5}AQ3GmMeoPXozyRU4wsEDXA==
```

### <a name="syntax-changerecords"></a>Change records

Aside from the obvious `add` records mentioned above, there are three change record formats: `rename`, `modify`, and `delete`. **rename records.** Like every other record, `rename` states the (original) distinguished name of the name in the header line. Next is one additional line stating the new distinguished name.

The complication is that LDAP's moddn operation needs to be told what to do with the old relative DN if there is a new one. The old one can be kept as an additional attribute value or deleted in favour of the new one.

In ldapvi, this choice is made using the left-hand side of the second line. It is either "add" or "replace".

```
# example for "deleteoldrdn" behaviour:
rename: cn=blub4,dc=lichteblau,dc=com
replace: cn=blub3,dc=neu,dc=com

# alternatively, the old RDN can be kept:
rename: cn=blub3,dc=lichteblau,dc=com
add: cn=blub4,dc=neu,dc=com
```

In LDIF, the same changes would be written as:

```
# this is LDIF, not ldapvi syntax!
dn: cn=blub4,dc=lichteblau,dc=com
changetype: modrdn
newrdn: cn=blub3
deleteoldrdn: 1
newsuperior: dc=neu,dc=com

dn: cn=blub3,dc=lichteblau,dc=com
changetype: modrdn
newrdn: cn=blub4
deleteoldrdn: 0
newsuperior: dc=neu,dc=com
```

**modify records.** These records state changes to attributes, processed in order. Attributes can be changed by replacing their existing values with a new set of values, adding those values to the existing ones, or removing only selected old values.

Example:

```
# Let's add classes, delete a comment and remove cn entirely:
modify: dc=bar,dc=lichteblau,dc=com
add: objectClass
: posixAccount
: specialAccount
delete: comment
: dummy user
replace: cn
```

In LDIF, this would be:

```
# this is LDIF, not ldapvi syntax!
dn: dc=bar,dc=lichteblau,dc=com
changetype: modify
add: objectClass
objectClass: posixAccount
objectClass: specialAccount
-
delete: comment
comment: dummy user
-
replace: cn
-
```

**delete records.** These are rather simple, they consist just of the header line.

```
delete: dc=acme,dc=com
```

In LDIF, this would be:

```
# this is LDIF, not ldapvi syntax!
dn: dc=acme,dc=com
changetype: delete
```

### <a name="syntax-ldif"></a>Using LDIF syntax

When invoked using [`--ldif`](Command-line-arguments#parameter-ldif), ldapvi will use [RFC 2849](http://www.rfc-editor.org/rfc/rfc2849.txt) syntax instead of its own special syntax.

However, there is a special marker in each entry:

Existing entries are presented for editing with an additional marker on the second line, just after the `dn:` line. This line states the (numeric) *key* that would appear in the header line if the entry had been printed in ldapvi syntax.

(New entries can have the same line, with `add` as their key, but records with neither `ldapvi-key` nor `changetype` are automatically assumed to be new entries to add.)

Also, `control:` is not supported.

Examples:

```
# Existing entry
dn: dc=lichteblau,dc=com
ldapvi-key: 0
objectClass: top
objectClass: dcObject
objectClass: organization
o: lichteblau
dc: lichteblau

# New entry
dn: cn=admin,dc=lichteblau,dc=com
# next line is optional
ldapvi-key: add
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: admin
description: LDAP administrator

# Changerecord (standard LDIF syntax)
dn: cn=blub4,dc=lichteblau,dc=com
changetype: modify
delete: seeAlso
seeAlso: cn=dort
-
```

## <a name="bnf"></a>ldapvi syntax (BNF)

As explained above, ldapvi has its own, vaguely LDIF-inspired syntax. For a precise definition, see `ldapvi-file` below.

LDIF is defined in [RFC 2849](http://www.rfc-editor.org/rfc/rfc2849.txt).

RFC 2849 modifies the language generated by its BNF grammar with the "Notes on LDIF Syntax" (2) and (3) presented there. These notes do not apply to ldapvi syntax as stated: Line folding and comments can be used, but are allowed specificially by our modified BNF, not hacked into the rules later. Line folding is allowed only in LDIF-compatible attribute values and comments. ldapvi files cannot be read line-by-line without knowing the encoding of those lines, since newlines are permitted in certain attribute value representations.

The following rules are used as defined in RFC 2849 and not reproduced here: AttributeDescription, SAFE-STRING, BASE64-STRING, SPACE.

**Changes to the RFC 2849 BNF grammar.**

```
ldapvi-file = vspace ldapvi-record
              *(vspace SEP vspace ldapvi-record) vspace
ldapvi-record = ldapvi-attrval-record
	        / ldapvi-rename-record
		/ ldapvi-modify-record
ldapvi-attrval-record = *(comment) dn-spec 1*(*(comment) attrval-spec)
ldapvi-rename-record = *(comment)
                       "rename" distinguishedName SEP
		       ("add" / "replace") value-spec SEP
ldapvi-modify-record = *(comment)
                       "modify" distinguishedName SEP
		       1*(*(comment) mod-spec)
mod-spec = ("delete" / "add" / "replace") ad-value SEP
	   *(value-enc SEP)

vspace = *(comment / sep)
comment = "#" *(ldif-char) *(SEP " " *(ldif-char)) SEP

dn-spec = key distinguishedName SEP
key = number / "add"
distinguishedName = value-spec                  ;encoding an RFC 2253 DN

attrval-spec = AttributeDescription value-spec SEP
value-spec = value-simple / value-enc
value-simple = SPACE escaped-string             ;escape CR/LF with '\\\\'
value-enc = (":;" SPACE escaped-string /        ;ditto
             ":" SPACE 0*1(SAFE-STRING          ;LDIF compatible
                           *(SEP " " *SAFE-CHAR)) /
             "::" SPACE BASE64-STRING /         ;ditto
             ":" number SPACE 0*1(octet) /      ;exactly `number' octets
             ":<" SPACE url /                   ;only file:// supported
             ":crypt" SPACE password /          ;for userPassword
             ":cryptmd5" SPACE password /
             ":md5" SPACE password /
             ":smd5" SPACE password /
             ":sha" SPACE password /
             ":ssha" SPACE password /
             ;; other encoding markers reserved
            )

octet = %x00-ff
number = 1*(%x30-39)                            ;any decimal number
ldif-char = unescaped-char / %x5c                ;any except for CR/LF.
unescaped-char = %x00-%x09 / %x0a-%x0c / %x0d-%5b / %x5d-%ff
escaped-string = *(unescaped-char / %x5c %x0a / %x5c %x0d / %x5c %x5c)
password = 0*ldif-char
SEP = LF                                        ;this is a unix program!

ad-value = value-spec  ;parsing as an AttributeDescription
```

## <a name="bugs"></a>Reporting bugs

Please report bugs to the ldapvi mailing list for archival purposes.

Address: [ldapvi@lists.askja.de](mailto:ldapvi@lists.askja.de)
