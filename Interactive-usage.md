# Interactive usage

After quitting from the editor, one of three things can happen:

- If ldapvi detects that nothing in the file has changed, it will quit.

  ```
  No changes.
  ```

- Syntax error: Oops. In this case you only have two options:
  You can either re-edit the file and fix the error (type `e`) or give up and quit (type `Q`). As in all menus, type `?` for interactive help.

  ```
  Error: Space at beginning of line.
  What now? [eQ?]
  ```

- Regular usage: ldapvi has compared your changed file with the original contents and reports on the changes found:

  ```
  add: 2, rename: 1, modify: 0, delete: 1
  Action? [yYqQvVebB*rsf+?]
  ```

If all is well, you are now in the main loop. Your options are:

**Edit - diff - fail.** To continue, type `y`.

- `y` -- commit changes

ldapvi will contact the LDAP server apply all changes. First, entries are processed in order of the changed file, then all entries missing from the file are deleted.

- `e` -- open editor again

If any LDAP operation fails while processing the file, ldapvi will stop, report the error, and wait for your choice. To correct such an error, go back to the editor. Your will find all previously processed entries removed from the file, with the failing change at the top. After changing the file, you will be back at the prompt.

```
Action? [yYqQvVebB*rsf+?] y
ldap_modify: Strong(er) authentication required (8)
        additional info: modifications require authentication
Error at: cn=blub4,dc=lichteblau,dc=com
add: 0, rename: 0, modify: 1, delete: 0
Action? [yYqQvVebB*rsf+?]
```

- `Y` -- commit, ignoring errors

Apply all changes as if invoked with [`--continue`](Command-line-arguments#parameter-continue) ignoring all errors without further warning. (Make sure to save changes to an external file before using this option if they were important. Invalid changes will be lost otherwise.)

**Reviewing changes.** Before applying the changes, you can inspect them in either LDIF syntax or ldapvi's special changerecord syntax.

- `v` -- view changes as LDIF change records

- `V` -- view changes as ldapvi change records

LDIF syntax is useful if you want to copy and paste changes into a file for later processing with other LDAP tools. ldapvi syntax is usually easier to read (less Base 64) and can also be entered directly into the editor.

- `+` -- rewrite file to include schema comments

This will update the file to include schema comments and re-enter the editor afterwards. This works like the [`--may`](Command-line-arguments#parameter-may) command line option, but is based on the current contents of the file rather than the original entries, useful when changing the class of an entry.

Note that this command will rewrite the entire file and wipe out all comments present before invoking it.

**Logging in.** One way to bind to the LDAP server is to specify user name and credentials at startup using command line options or configuration files. The other is to simply start without authentication and login later.

When relying on binding after editing, keep in mind that some information will not be returned by the LDAP server unless user authorization permits it in the first place. For example, a `userPassword` can usually only be displayed and edited if you are bound as that user or root upon startup.

- <a name="key-b"></a>`b` -- show login dialog and rebind

This option will ask for your user name and password (in the case of simple authentication) or various SASL parameters (as requested by the SASL library).

For simple authentication, the user name can be either an DN or a search filter. In the latter case, it must be written with parentheses around it.

```
Action? [yYqQvVebB*rsf+?] b

--- Login
Type M-h for help on key bindings.

Filter or DN: (cn=admin)
    Password: ********
OK, bound as cn=admin,dc=lichteblau,dc=com.
```

Same example with SASL:

```
Action? [yYqQvVebB*rsf+?] b
SASL/DIGEST-MD5 authentication started

--- SASL login
Type M-h for help on key bindings.

authorization name:
authentication name: admin
           password: ********
SASL username: admin
SASL SSF: 128
SASL installing layers
Bound as authzid=, authcid=admin.
```

Note that all non-password values are saved into `~/.ldapvi_history`, so after entering them once, "cursor up" or incremental search (`C-r`) will save you from having to type them again.

- `B` -- toggle SASL

Use this key to switch between simple authentication and SASL at run time:

```
Action? [yYqQvVebB*rsf+?] B
SASL authentication enabled.
SASL mechanism: DIGEST-MD5 (use '*' to change)
Type 'b' to log in.
```

- `*` -- set SASL mechanism

When the SASL dialog is shown, it is too late to switch the SASL mechanism. Type `*` to set it at run time.

```
Action? [yYqQvVebB*rsf+?] *
SASL mechanism: DIGEST-MD5
Type 'b' to log in.
```

**"Oops".** You can skip one change to proceed with the rest.

- `s` -- skip one entry

Removes the topmost entry from the data file.

- `f` -- forget all deletions

This is useful if you have deleted entries from the file accidentally (or intentionally) and still want to commit other change records in the same file.

This option does not affect explicit deletion records.

**Bailing out.** There is a gentle way to quit and a hard one.

- `q` -- save changes as LDIF and quit

- `Q` -- discard changes and quit

`q` will save your changes to a new file, print the file name, and quit only then. This way your changes do not get lost and you can feed them into ldapmodify at a later time.

```
Action? [yYqQvVebB*rsf+?] q
Your changes have been saved to ,ldapvi-xenon-20094.ldif.
```
