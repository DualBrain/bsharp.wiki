`NAME old filename AS new filename`

To change the name of a disk file.

`old filename` must exist and `new filename` must not exist; otherwise, an error results.

After a `NAME` command, the file exists on the same diskette, in the same disk location, with the new name.

```vb
NAME "ACCTS" AS "LEDGER"
```

The file formerly named `ACCTS` will now be named `LEDGER`. The file content and physical location on the diskette is unchanged.
