# Definitions keys

The public halves of the definitions keys (`defs-1.pub.pem`, the backup
`defs-2.pub.pem`): the release workflow checks every signed file against
them. They must be the same keys as in the openebus repository
(`firmware/keys/definitions/`), which the firmware trusts. The private keys
are never here (RELEASING.md).
