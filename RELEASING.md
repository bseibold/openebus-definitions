# Releasing the definitions

Adapters download device definitions from the openebus update server
(`https://bseibold.github.io/openebus/updates/definitions/v1/`), which serves
the newest release of this repository to adapters on every channel,
independent of firmware releases. Each file must be signed with a
**definitions key**: the downloads use HTTPS without certificate checks, so
the signature proves a file comes from this project. A definitions key
cannot sign firmware.

`defs-1` is kept on GitHub and signs in CI: a definition file holds no
code, so a stolen key could at worst make adapters decode wrongly, which
uploading a file to an adapter can as well. `defs-2` is the offline backup;
the firmware trusts both.

## Once

1. `keys/` holds `defs-1.pub.pem` and `defs-2.pub.pem`, the same as
   `firmware/keys/definitions/` of the openebus repository (variable
   `OPENEBUS_DEFINITIONS_KEYS=defs-1,defs-2` there).
2. Environment `release` of this repository: secret `DEFINITIONS_KEY` with
   the contents of `defs-1.pem`; optionally a required reviewer and
   deployment tags `v*` only.

## Each release

1. `openebus-ref` names the openebus commit whose `openebus` tool builds the
   files; change it when the tool changes. CI checks every push with it.
2. Tag with the date (a second release on one day: `.2`) and push the tag:
   `git tag v2026.12.19 && git push origin v2026.12.19`. The release
   workflow checks, builds and signs every device file, checks every
   signature against `keys/`, publishes
   `openebus-definitions-<version>.tar.gz` with `SHA256SUMS`.
3. The openebus update server picks it up in its daily run (04:17 UTC),
   checks every signature again and serves the files. At once: `gh workflow
   run pages.yml -R bseibold/openebus --ref main`.

If `defs-1` is lost or leaked: sign with `defs-2`, make a new key and
release firmware that trusts the new pair.

`v1/` is definition image format 1 (`OEDI`), the contract with the firmware.
Files needing a newer format go under a new path next to `v1/`, once
firmware that reads it is out.
