<div align="center">

# ServerCrate

**Zero-knowledge encrypted Restic backup hosting.**
Private. Cryptographic. No egress fees.

[servercrate.net](https://servercrate.net/) · [Security model](https://servercrate.net/security/) · [Warrant canary](https://servercrate.net/warrant-canary/) · [PGP key](https://servercrate.net/pgp/)

</div>

---

We build encrypted offsite backup infrastructure for sysadmins, homelabs, and developers who take recovery seriously. Every Restic vault is encrypted on your machine before anything is uploaded, so we hold ciphertext only.

### What we ship publicly

| Repo | What it is |
|------|------------|
| [`restic-toolkit`](https://github.com/servercrate/restic-toolkit) | Restic helper scripts, a restore drill and systemd units. Works with any Restic backend — not just ours. |

### How we operate

- **Zero-knowledge Restic vaults.** Your encryption password never touches our infrastructure.
- **Bitcoin payments via self-hosted [BTCPay](https://btcpayserver.org/).** Card and PayPal work too.
- **Published warrant canary** signed every month with our team PGP key.
- **One isolated vault per customer** on ZFS, with an append-only backup key and daily storage snapshots kept 14 days.
- **Engineering-first support** — direct, technical, on the record.

### Contact

- General: hello@servercrate.net
- Security: security@servercrate.net (PGP `AAB2 A06A E5F9 187B 9565 4584 C1B0 7D4D F41C B15F`)

---

<div align="center"><sub>Run by engineers in Los Angeles, California.</sub></div>
