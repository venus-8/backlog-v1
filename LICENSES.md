# License registry

Canonical license texts for `venus-8` public repos. The default for every new public repo is MITNC-1.0 (`licenses/MITNC-1.0.txt`); another one only when explicitly asked for. When publishing a product, copy the text into that repo’s root as `LICENSE` and fill product-specific copyright / `Required Notice` lines where the chosen license asks for them.

This repository’s own root `LICENSE` stays the license of **backlog-v1** itself (MITNC-1.0). Files under `licenses/` are the shared registry, not a change of that choice.

| File | SPDX / short name | Upstream | Typical use here |
|---|---|---|---|
| [`licenses/MITNC-1.0.txt`](licenses/MITNC-1.0.txt) | LicenseRef-MITNC-1.0 | https://github.com/the-shop/mitnc | Default for new repos (e.g. this repo) |
| [`licenses/MIT.txt`](licenses/MIT.txt) | MIT | https://opensource.org/licenses/MIT | Permissive opensource, only when asked for |
| [`licenses/PolyForm-Noncommercial-1.0.0.txt`](licenses/PolyForm-Noncommercial-1.0.0.txt) | PolyForm-Noncommercial-1.0.0 | https://polyformproject.org/licenses/noncommercial/1.0.0 | Noncommercial products |

Add a new license by dropping its canonical text under `licenses/` and a row in this table. Do not invent license text.
