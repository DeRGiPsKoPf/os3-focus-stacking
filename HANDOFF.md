# Handoff – current state of work

**Updated:** 2026-12-13 · branch `main` of the public repo `DeRGiPsKoPf/os3-focus-stacking`

Development is not actively ongoing; anyone may continue. Open work is also tracked as GitHub issues.

## Current goal

**Step 4 – Pyodide, real stacking in the browser** (see `ROADMAP.md`): built and tested on real photos from a local
folder; everything left needs a scanner. Step 3a is done except trying two-stage deletion on a scanner; the
calibration pre-scan is deferred. Then Step 4a (HTTPS on the Pi).

## Where the work lives

| What | Where | State |
|---|---|---|
| This repo | GitHub `DeRGiPsKoPf/os3-focus-stacking`, `main` | public since 2026-12-13 (re-created with a clean history) |
| Client work | public fork `DeRGiPsKoPf/OpenScan3-Client_RemoteStacking`, branch `feature/stacking-tab` (its default), checked out next to this repo as `os3-stacking-client` | rebased onto upstream 0.9.0 on 2026-12-13; its own `HANDOFF.md` tracks the client state |
| Base of the client branch | upstream `develop` at `4c3f923` (release 0.9.0) | was 0.8.0 `d4da05e` until 2026-12-13 |
| Test scanner | any OpenScan3 on the LAN (default host `openscan.local`, HTTP only, API v0.9) | earlier live tests used scans of 10 and 100 positions with 4 focus steps |
| Test photos | not in git; `stack example/` is ignored for them | see below |

**Test photos.** Two public brackets come from `github.com/PetteriAimonen/focus-stack` (MIT licence),
`examples/depthmap` (10 photos) and `examples/pcb` (7). Copy each bracket to
`stack example/os3/<name>/scan01/scan01_000_fsSS.jpg` (SS = 00, 01, … in file order) and run `os3stack stack` on it
for the reference results. The Step 1–4 numbers below also used a third, non-public bracket (4 photos, 1037×1555).

**Setup.** `python/.venv` with `pip install -e ".[dev]"` (OpenCV pinned to 4.11.0.86; `pytest`: 55 passed); Node 22
and `npm install` in the client (also fetches Pyodide into `public/pyodide/`).

## Last state

- 2026-12-13 **published** (no code changes, no tests on a scanner or in a browser):
  - This repo re-created as public with a clean history (only the noreply author identity, `1d9be98`, `7f5088e`).
    The client moved from a private backup repo to the public fork `DeRGiPsKoPf/OpenScan3-Client_RemoteStacking`
    (default branch `feature/stacking-tab`), rebased onto upstream 0.9.0 (`4c3f923`); the only conflict was the nav
    entry next to upstream's new "Scan Wizard". Build, ESLint on our paths and types checked, no browser run yet (#1).
  - READMEs rewritten in both repos: status, how to check both out side by side, thanks to the OpenScan team,
    "not actively developed, anyone may continue". The fork's README repeats the step table from this README with
    links to the issues (client `1e782ff`).
  - **CI, green in both:** here `.github/workflows/tests.yml` – `pytest` on Python 3.11 and 3.13 plus
    `sync_client_python.py --check` against the fork; in the fork `.github/workflows/stacking.yml` – ESLint on our
    paths and `npm run build`, including the Pyodide fetch with SHA-256 check (couldn't be run in the cloud session
    for lack of network access to jsdelivr, so CI is the first proof it still works).
  - Open work filed as issues **#1–#10** (below).
  - **Licence:** upstream OpenScan3-Client has no licence file; the old "GPL-3.0 matching OpenScan3-Client" claims
    were wrong and are corrected. GPL-3.0 here follows OpenScan3; in the fork only our additions are GPL-3.0.
  - `npm run build` does not run ESLint (it passed with upstream 0.9.0's 3 lint errors); docs corrected.
  - HANDOFF/CLAUDE.md/AGENTS.md of both repos without machine-specific notes.
  - **Guides for Windows beginners in the fork:** `TESTING.md` (run the app on the PC, sample photos via
    `testing/make-test-scan.mjs`, optional comparison with `os3stack`). The fork's CI now also builds a `.deb` for the
    scanner's Pi and checks it for the Pyodide engine (artifact `openscan3-client-with-stacking-tab`); its install
    guide `PI-INSTALL.md` is on hold until tried on a Pi (client HANDOFF says how to restore it). A dev-server smoke test on 0.9.0 passed with "Simulate (dev)"; the real
    Pyodide backend in a browser on 0.9.0 (#1) and the Pi guide on a real Pi are still unchecked. The maintainer reports
    an earlier run on a Raspberry Pi 3 with OS3 (details not recorded).
- 2026-10-19 **Step 4** – here `9fc7c5f`, client `f1623c0` after the rebase (details in its `HANDOFF.md`):
  - Pyodide 314.0.7 (OpenCV 4.11, numpy) runs everything `os3stack` needs, `findTransformECC` included.
  - **Reference pinned to `opencv-python-headless==4.11.0.86`** (`python/pyproject.toml`): OpenCV 5.0 merged 11–13 %
    of pixels differently from 4.11 on identical input; native 4.11 vs. Pyodide ≤ 0.012 %.
  - **JPEG in the browser:** Pyodide's OpenCV decodes 4.8 % of pixels differently (other JPEG library); Chromium's
    decoder and encoder match OpenCV's libjpeg-turbo pixel for pixel, EXIF orientation 3/6/8 included. So the worker
    decodes/encodes, Python only computes.
  - `os3stack`: injectable image loader (`calibrate(..., load=)`, `merge_batch`, `combine_batch_calibrations`),
    results byte-identical to before; `tools/sync_client_python.py` copies the modules into the client (`--check`).
  - Pyodide + numpy + OpenCV **bundled with the client** (~26 MB, offline-capable), decided by the maintainer.
  - Results (3 real brackets, 4–10 photos, 1–3 MP): merge with reference matrices 0.008–0.38 % differing pixels, mean
    ≤ 0.005/255; own calibration ≤ 0.0125 px from the reference; 9–14 s per run incl. Python start.
  - Spec §3.1/§7/§8 (sync, bundling, browser JPEG, calibration tolerance 0.05 px, end-to-end mean only), `ROADMAP.md`
    Step 4 status, `CHANGELOG.md`, `CLAUDE.md` (stack, architecture, decisions).
- 2026-10-19 `7ec805b`: **calibration pre-scan deferred**; full reasoning in `ROADMAP.md` "Open decisions".
- 2026-10-18: **two-stage deletion** (client `1b9c8dd` after the rebase, spec §5.4 `originalsDeletedAt` here `ad1e16e`); firmware
  read: OS3's delete removes file, metadata and `scan.photos` entry; scan resume goes by `current_step`.
- Earlier: Step 3a live stacking, run file + resume, local Source (see `ROADMAP.md`).

## Open work (in order)

**Without a scanner** (next session):

1. Memory and speed at full size (#3): build synthetic brackets at 16 MP × 12 steps from the test photos (upscaled), run
   them through the Pyodide backend in the browser. If WebAssembly memory gets tight (the reference pre-warps every
   step, ~1.3 GB, limit 4 GB): merge with one aligned image at a time, like OS3 itself – same result for untiled.
2. Defuse the `.mjs` risk before the Pi test (#2): serve the build locally with wrong MIME types to see what breaks, check
   which types Raspberry Pi OS's nginx `mime.types` knows, and build the fallback via Pyodide's classic `pyodide.js`
   if needed.
   Also run the client once in a browser on the rebased 0.9.0 base (#1; only build, lint and types were checked).
3. `os3stack`: option to calibrate from the first N positions (`leading`), so the `leading` vs. `spread` measurement
   can run as soon as a 100-position scan is downloaded (#6).
4. Prepare the upstream PR (#10): keep or drop the demo data, PR branch without the fork-only files (`CLAUDE.md`,
   `HANDOFF.md`, `README.md`, `.github/workflows/stacking.yml`), check upstream `develop` and rebase, draft the PR text (incl. why `package.json`, `.gitignore` and one ESLint line are touched).
5. Step 5 (WebGPU, #8): can be built and checked against Pyodide with local photos; the biggest item, start after 1–4.

**Needs the scanner:**

1. Step 4 on the Pi (#2): deploy the client build (or `npm run build` + copy) and check that nginx serves
   `/pyodide/v314.0.7/pyodide.mjs` as JavaScript and `.wasm` as `application/wasm` (`curl -I`); then a live run.
2. Memory at the real size (#3): 16 MP × 12 steps (the reference pre-warps every step, ~1.3 GB in WebAssembly; limit 4 GB).
3. Compare with OS3's own output (#4): let OS3 stack a test scan, download it, `os3stack compare` (with
   `os3stack stack --calibration <OS3's calibration_scanXX.json>` to separate merge from calibration). Read the Pi's
   OpenCV version: `python3 -c "import cv2; print(cv2.__version__)"`.
4. A real 100-position scan: confirm Step 1, measure `leading` vs. `spread` (decides the pre-scan;
   `os3stack` needs a small option to calibrate from the first 3 positions; #6).
5. Two-stage deletion on a throwaway scan (#5): set `DELETION_ENABLED = true` in the client's `store.ts` locally (don't
   commit until tested); live and finished; deleting while OS3 still captures must not lose `scan.photos` entries.
6. Step 4a (#7): ask the maintainers where `openscan3-system-config` lives and whether they want HTTPS by default.

## Known problems

- Clones made before 2026-12-13 don't fit anymore: this repo was re-created (same content, rewritten history) and the
  client branch was rebased. Clone both again, or point the client's `origin` at the fork and reset
  `feature/stacking-tab` to `origin/feature/stacking-tab`.
- The step table lives in two READMEs (here and in the fork); update both when a step changes.

- Not verified against OS3's own stacked output yet (item 3); "same quality" is expected, not proven.
- OS3 v0.9 sends tasks over `/ws/tasks` without `run_args`; the client matches the scan task by `scan.task_id` instead.
  Upstream's own `taskUtils` (`getScanIdentifier`) has the same blind spot – possibly worth an upstream issue.
- Folder dialog (`showDirectoryPicker`) needs Chrome/Edge or Brave with `brave://flags/#file-system-access-api`, and a
  secure context (`localhost` or HTTPS) – not the dev server's network URL, not the Pi's HTTP page.
- `tools/check_upstream.py` fails with "not a git repository" if its default cache in the temp folder survives without `.git`;
  pass `--cache <empty dir>`.
- `docs/spec/helper-http-api.md` and spec §2/§6 still describe the superseded cross-origin pairing; rewrite at Step 6.

## Decisions pending

| Question | Options | Status |
|---|---|---|
| Calibration pre-scan, if the measurement shows `leading` isn't good enough | Scan-page touch point as a separate upstream PR/issue (preferred) · own form in the Stacking tab | deferred 2026-10-19; decide after the measurement |
| If the Pi's nginx serves `.mjs` wrongly | load Pyodide's classic `pyodide.js` instead · ask for an nginx MIME entry (`openscan3-system-config`) | decide after the Pi check |
| HTTPS-by-default on the Pi | as planned in Step 4a · maintainers prefer to do it themselves (then an issue) | ask maintainers before Step 4a |
| Upstream PR target branch | `develop` (our base) · `main` | confirm with maintainers before the PR |
| Licence of the client contribution | upstream has no licence file; our additions are GPL-3.0 | clarify with the OpenScan maintainers before the PR (#10) |
| Port-aware API URL PR (`app/src/stores/apiConfig.ts`) | separate upstream PR · developer mode only | open, prerequisite for Step 6 |
| Overlap `AGENTS.md` / `ROADMAP.md` / `CLAUDE.md` / `HANDOFF.md` | keep all four · merge `AGENTS.md` into `CLAUDE.md` | open |
