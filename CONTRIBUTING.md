# Contributing

Corrections and improvements are welcome. Accuracy matters more than length here.

## Good contributions

- Fixing a setting that is wrong, renamed or removed in a current Paper, Purpur, Velocity or BungeeCord release.
- Fixing an nftables or sysctl line that fails to load or behaves differently than described.
- Adding a setting or technique that really helps, with a link to official documentation or source code that shows it exists.
- Making an explanation shorter or clearer.

## Please do not

- Add settings you have not tested, or values copied from other guides without a reason.
- Add links to paid products or services, or turn the docs into plugin recommendation lists.

## How

1. Open an issue describing the problem, or open a pull request directly for small fixes.
2. For config changes, say which software version you tested on, and paste the output of `nft -c -f` or `sysctl --system` where relevant.
3. Keep the writing style: plain English, sentence case headings, placeholders marked `CHANGE_ME`.

By contributing, you agree your contribution is licensed under the MIT license in [LICENSE](LICENSE).
