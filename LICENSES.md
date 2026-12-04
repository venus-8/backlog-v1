# License registry

Canonical license texts for `venus-8` public repos. Pick one when publishing a product; copy it into that repo’s root as `LICENSE` and fill product-specific copyright / `Required Notice` lines where the chosen license asks for them.

This repository’s own root `LICENSE` stays the license of **backlog-v1** itself (MIT). Files under `license/` are the shared registry, not a change of that choice.

| File | SPDX / short name | Upstream | Typical use here |
|---|---|---|---|
| [`license/MIT.txt`](license/MIT.txt) | MIT | https://opensource.org/licenses/MIT | Permissive opensource (e.g. this repo) |
| [`license/PolyForm-Noncommercial-1.0.0.txt`](license/PolyForm-Noncommercial-1.0.0.txt) | PolyForm-Noncommercial-1.0.0 | https://polyformproject.org/licenses/noncommercial/1.0.0 | Noncommercial products (e.g. ShotSumo) |

Add a new license by dropping its canonical text under `license/` and a row in this table. Do not invent license text.
