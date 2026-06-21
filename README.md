# pactia-io

Published **stack**, **protocol**, **surface**, and **vertical** packages for Pactia.

Domain-neutral intent lives in [pactia-lang/kernel](https://github.com/pactia-lang/kernel). This repo answers **how** — platform law, wire formats, UI stacks, and domain patterns.

Publish target: **`github.com/pactia-lang/pactia-io`** (git remote + semver tags, Go-style).  
Consume with: `import @pactia/<name>;` in `product.pactia` / package `index.pactia`.

---

## Role in the stack

| Layer | Examples in this repo | Owns |
| --- | --- | --- |
| **Stack** | `@pactia/rust-anb` | Language, framework, CI, deploy defaults |
| **Protocol** | `@pactia/protocol-rest` | Wire validation — REST method/path, gRPC, GraphQL |
| **Surface** | `@pactia/html-css-js` | UI / static-site stack registration |
| **Vertical** | (future) | Domain entities and patterns — payments, catalog, compliance |

Kernel tags describe *what*. Packages here supply implementations and wire rules.

---

## Repository layout

```text
pactia-io/
  README.md
  rust-anb/           # @pactia/rust-anb — backend stack macro + service helpers
    pactia.toml
    index.pactia
  protocol-rest/      # @pactia/protocol-rest — REST wire JSON Schema
    pactia.toml
    schemas/
  html-css-js/        # @pactia/html-css-js — static / progressive surface stack
    pactia.toml
    index.pactia
```

Each package is **`pactia.toml` + `index.pactia`** (and optional schemas or assets). No generated JSON manifest.

---

## Packages

| Package | Version | Kind | Import |
| --- | --- | --- | --- |
| `@pactia/rust-anb` | 1.0.0 | stack | `#rust_anb`, `#list`, `#paginated`, `#detail` |
| `@pactia/protocol-rest` | 1.0.0 | protocol | validates `@api` `method` / `path` when imported |
| `@pactia/html-css-js` | 1.0.0 | surface | `#html_css_js` on product block |

Depends on `@pactia/kernel` from the kernel repo (not vendored here).

---

## Development

```bash
# validate a package parses (from pactiac checkout)
cd ../pactiac && node --import tsx -e "
  import { readFileSync } from 'fs';
  import { parseSyntaxTree } from './src/passes/parse/recursive-descent-parser.js';
  parseSyntaxTree({ source: readFileSync('../pactia-io/rust-anb/index.pactia', 'utf8'), entryFile: 'index.pactia' });
  console.log('ok');
"
```

Products pin versions in `pactia.toml` / `pactia.lock` and vendor under `.pactia/packages/` for offline builds.

---

## License

MIT — see LICENSE when added.
