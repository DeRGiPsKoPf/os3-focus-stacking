# OS3 Focus Stacking

*Work in progress — not ready for everyday use. Use at your own risk.*

[OpenScan3](https://github.com/OpenScan-org/OpenScan3) scans a turntable
position by taking a bracket of photos at different focus distances, then
needs that bracket stacked into one sharp image before it's usable for 3D
reconstruction. Today that stacking happens on the Raspberry Pi as a
separate step, after the *entire* scan — hundreds of positions, a dozen-plus
photos each — is already captured. This project moves that work into the
browser tab you're already watching the scan from: as soon as one
position's bracket finishes, it gets stacked while the camera moves on to
the next one, so by the time the scan ends, only the very last position is
still waiting.

Many thanks to the OpenScan team — [esto-openscan](https://github.com/esto-openscan)
and all contributors of [OpenScan3](https://github.com/OpenScan-org/OpenScan3)
and [OpenScan3-Client](https://github.com/OpenScan-org/OpenScan3-Client). This
project builds entirely on their scanner, their API and their stacking
algorithm.

## The two repositories

| Repository | What's in it |
|---|---|
| **this one** | plan ([ROADMAP.md](ROADMAP.md)), compute interface ([docs/spec/](docs/spec/compute-interface.md)), Python reference implementation `os3stack` ([python/](python/)), tools |
| **[DeRGiPsKoPf/OpenScan3-Client_RemoteStacking](https://github.com/DeRGiPsKoPf/OpenScan3-Client_RemoteStacking)** | a fork of OpenScan3-Client with the "Stacking" tab (branch `feature/stacking-tab`), which runs a verbatim copy of `os3stack` in the browser |

Check both out side by side; the tools here expect the client in a folder
named `os3-stacking-client`:

```bash
git clone https://github.com/DeRGiPsKoPf/os3-focus-stacking.git
git clone https://github.com/DeRGiPsKoPf/OpenScan3-Client_RemoteStacking.git os3-stacking-client
```

## What it is

- **An additive "Stacking" tab inside OpenScan3-Client** — not a separate
  app, not an iframe: the same Vue app with one more tab next to "Scan",
  aimed at an eventual upstream pull request. The `OpenScan3` firmware
  itself isn't touched.
- **Served by the Pi, computed in your browser** — nothing to install.
  Python runs in a Web Worker through [Pyodide](https://pyodide.org),
  bundled with the client so it works offline.
- **The same algorithm OpenScan3 already uses** (`stacking.py`'s ECC
  alignment + Laplacian² sharpness, per-pixel maximum) — not a re-implementation:
  the browser runs this repository's Python reference itself, near
  bit-exact. Results shouldn't change, only where and when they're computed.
- **Tiled from the start**, so it can scale to a full-resolution sensor.
- Planned: a faster WebGPU path, and a small optional local helper program
  for scans too large for the browser.

## Status

| Step | State |
|---|---|
| 0–2: compute interface, Python reference, tiling + compare tool | done |
| 3, 3a: Stacking tab, live stacking during a scan, resume, local folder as source, two-stage deletion (locked) | done; deletion not tried on a scanner |
| 4: real stacking in the browser (Pyodide) | built, tested on real photos (1–3 MP) from a local folder; not yet on a Pi |
| 4a: HTTPS on the Pi (needed for folder saving from the Pi-served page) | planned |
| 5: WebGPU | planned |
| 6, 6a: local helper | planned |

What's open and in which order: [HANDOFF.md](HANDOFF.md) and the
[issues](https://github.com/DeRGiPsKoPf/os3-focus-stacking/issues).

## Contributing

Development is not actively ongoing. Anyone who wants to continue is
welcome to — fork it, open issues or pull requests. Start with
[ROADMAP.md](ROADMAP.md) (every decision and why), then
[AGENTS.md](AGENTS.md) (layout, conventions, upstream change check) and
[HANDOFF.md](HANDOFF.md) (current state). `CLAUDE.md` is the same
information condensed for coding agents.

```bash
cd python
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest
```

Test photos never go into the repo; [HANDOFF.md](HANDOFF.md) says how to
get public ones.

## License

GPL-3.0, like [OpenScan3](https://github.com/OpenScan-org/OpenScan3), whose
stacking code `os3stack` ports. See [LICENSE](LICENSE).
