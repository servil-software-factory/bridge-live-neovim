# Live `bolt-bridge` Mirror: `neovim/neovim` (`master`)

Continuously synced SHA-1 <-> native SHA-256 Git mirror verified by canonical 256-bit BLAKE3 ([`git-bolt`](https://github.com/servil-software-factory/git-bolt) + [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge)).

| Metric | Value |
|---|---|
| Updated (UTC) | `2027-01-02T06:36:52Z` |
| Upstream | `https://github.com/neovim/neovim.git` (`master`) |
| Total Commits Bridged | **39,302** (+5 this run in 0.24 s) |
| SHA-1 Tip | `022726f128a10408770017aa5719a2bc648f368c` |
| Native SHA-256 Tip | `d54b78342f7d87f28314156d2b6f3702352f59298cb8bdf27d7c8727ea4cec2d` |
| Canonical 256-bit BLAKE3 (`git-bolt` 6) | `tjqbcapw7vy9bgnnzv1tenya2jytxabbx9t62vhv30qre791yhn1` |
| Parity Verified (`bolt-bridge verify`) | **PASS** (14.47 s) |

## Native SHA-256 Git Bundle

- File: `neovim-sha256.bundle` (129.4 MiB)
- SHA-256: `98fa738b38b4f9d4d5509a233b8955ae95f620a12300bba36473577665d142e8`
- Clone natively as SHA-256: `git clone --branch master neovim-sha256.bundle repo && cd repo && git rev-parse --show-object-format`
