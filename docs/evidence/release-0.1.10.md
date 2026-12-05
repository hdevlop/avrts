# 0.1.10 release evidence

Date: 2026-12-05. Package: `@hdevlop/avrts@0.1.10`.

This release adds `avr.gpio.port(name).readPins()`, the port's effective pin levels as one
byte, so a host answering PINx reads itself no longer rebuilds the byte with one
`pin(n).read()` per pin. It also fixes the wire-level TWI slave transmitter: after the
controller's NACK (0xC0) or its last byte (0xC8) it leaves the addressed transfer and no
longer drives SDA from TWDR on the clocks that follow. KahrabaLab had carried both changes
as a patch to 0.1.9. See [the changelog](../../CHANGELOG.md).

## Preparation checks

| Boundary | Result |
| --- | --- |
| Tests | `bun test` passed all 3,055 tests across 91 files (3,052 carried over, 1 new for `readPins`, 2 new for the slave-transmitter release, one per timing mode); without the TWI fix both new TWI tests fail |
| Release gate | `bun run release:check` passed as npm's `prepublishOnly` lifecycle: typecheck, generated-core freshness, all 3,055 tests, demo build, eight Chromium E2E tests, library/declaration build and package smoke (88 files) |
| Downstream consumer | KahrabaLab, before publication, ran its Uno tests on 0.1.9 with both changes patched in: identical results to unpatched behaviour for port reads, and the color-sensor demo about 13% faster |
| Native oracle gates | **Not run** for this release: `oracle:simavr:compare`, `:result`, `:timing`, `:runtime`, `:optiboot` and `evidence:digital-models`. Neither change touches CPU, timer or interrupt timing, but no native comparison is claimed |
| Result fidelity | `bun run bench:result` **not run** |

## Final publication receipt

Published on 2026-12-05 as
[`@hdevlop/avrts@0.1.10`](https://www.npmjs.com/package/@hdevlop/avrts/v/0.1.10)
with public access and the `latest` tag, replacing 0.1.9.

The source release commit is
[`4b14db5828bca98d04a90b36e8761805b7f7139c`](https://github.com/hdevlop/avrts/commit/4b14db5828bca98d04a90b36e8761805b7f7139c).
This publication receipt was added in a subsequent documentation commit.

| Boundary | Verified result |
| --- | --- |
| Git source | Release commit pushed to `origin/main`; worktree clean at publication |
| Release CI | [Run 47512585863](https://github.com/hdevlop/avrts/actions/runs/47512585863) passed all four jobs: Ubuntu Node 22, Ubuntu Node 24, Windows Node 22 and browser E2E |
| npm upload | `npm publish --access public` from the clean release commit succeeded; `prepublishOnly` (the release gate) ran as part of the command and was not bypassed |
| Public registry | Registry `latest` is 0.1.10; its SHA-1 and 88-file count match the archive npm packed at publication |
| Published consumer | KahrabaLab installed 0.1.10 from the registry with its 0.1.9 patch removed (lockfile integrity as below): workspace typecheck clean; all its Uno, TWI and I2C tests passed. Three unrelated lab tests failed on parts still in progress there |
| Tag | Annotated `v0.1.10` pushed to origin, identifying release commit `4b14db5828bca98d04a90b36e8761805b7f7139c` |

Artifact: `hdevlop-avrts-0.1.10.tgz`, 88 files, 346.5 kB packed, 1.8 MB unpacked.

- SHA-1: `0bbf0a8ac5dfb19ccca98484188738ce1c2601fe`
- npm integrity: `sha512-hONPzvwnZB4EgCJQGBSRLOhzs3ujUBIGIMIPpnR9q3OYqlk64NXwCCnHp+OmgUnhyRfXJSX9UsPXdB/20sTTxg==`
- Registry tarball: <https://registry.npmjs.org/@hdevlop/avrts/-/avrts-0.1.10.tgz>

This local CLI publication did not generate an OIDC provenance attestation.
