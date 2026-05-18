<div align="center">

# ServerCrate

**Zero-knowledge encrypted Restic backup hosting.**
Private. Cryptographic. No egress fees.

[servercrate.net](https://servercrate.net/) · [Security model](https://servercrate.net/security/) · [Warrant canary](https://servercrate.net/warrant-canary/) · [PGP key](https://servercrate.net/pgp/)

</div>

---

We build encrypted offsite backup infrastructure for sysadmins, homelabs, and developers who take recovery seriously. Every repository is end-to-end encrypted by the client before it ever leaves your machine — we hold ciphertext only.

### What we ship publicly

| Repo | What it is |
|------|------------|
| [`restic-toolkit`](https://github.com/servercrate/restic-toolkit) | Production-grade Restic helpers, host pubkey, and example configs. Works with any Restic backend — not just ours. |

### How we operate

- **Zero-knowledge by construction.** Passphrases never touch our infrastructure.
- **Bitcoin payments via self-hosted [BTCPay](https://btcpayserver.org/).** No third-party processor on the payment path.
- **Published warrant canary** signed with our team PGP key, rotated on a fixed schedule.
- **Per-user ZFS datasets** with append-only repository options for ransomware-resistant offsite copies.
- **Engineering-first support** — direct, technical, on the record.

### Contact

- General: hello@servercrate.net
- Security: security@servercrate.net (PGP `AAB2 A06A E5F9 1879 B565 4584 C1B0 7D4D F41C B15F`)

---

<div align="center"><sub>Run by engineers in Los Angeles, California.</sub></div>
