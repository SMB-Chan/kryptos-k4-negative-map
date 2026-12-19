# Kryptos K4 Negative Map

[日本語版 README](README.ja.md) · **Interactive Map (GitHub Pages):** `https://smb-chan.github.io/kryptos-k4-negative-map/` *(once published)*

An open, falsifiable **negative map** of cipher spaces rigorously tested against **Kryptos K4** — using **only the 24 publicly confirmed crib letters**:

- `EASTNORTHEAST` at 0-based indices `21–33`
- `BERLINCLOCK` at 0-based indices `63–73`

K4 remains **unsolved**. This repository focuses on clearly distinguishing **what is closed** (with planted controls, shuffled-ciphertext controls, and independent cross-checks) from **what remains open**.

## Key Highlights (as of 2026-12-19)

- **Double Columnar Transposition × Fixed STD/KA Tableaux (Vig/Beau, 8 modes, 4 dir × 3 placements):**
  - Both widths `2–8` (all arbitrary column orders): closed through **`p = 24`** (P188–189 cribs-only through `p=20`; P216 `p=21–22`; P217 `p=23–24` in-search English trigram gate, 62/62 planted recovered).
  - At least one width `9–10` (all arbitrary column orders): closed through **`p = 12`** (P218, 0 survivors across 1,560 slices, random `E ≈ 0.012`, 46/46 planted recovered).
  - Widths `5–14` (dictionary keywords): closed through `p = 13` (16M general pairs, P212-E1) and `p = 14` (24.96M core×dict pairs, P210-D).
- **K3-Style Grid Rotations (1–3 stages) × Long Periods `p = 21–26` (P213):** 298,736 unique routes English-gated; K4 max `−3.765` vs 4 shuffled controls (`−3.61..−3.92`); 8/8 planted ranked #1.
- **Sanborn K1–K3 Plaintext & Draft Running Keys × K3/Columnar Transposition (P215):** 34 sources (fwd/rev) × ~391k transpositions × one arbitrary `26!` alphabet side (`~1.9×10¹¹` combinations each for 97-char and 93-char K4) → 0 hits.
- **93-char Body (3×31 rows, excluding `OBKR`, P214):** single col `w=2–12`, double col `w=2–8`, full `31!` width-31 (`I: p≤18`, `F: p≤6`), and K3 rotations `1–3` stages (`p≤26`) all match shuffled controls.
- **Other Major Closed Families:** Vigenère/Beaufort/Quagmire I–IV, autokey/LFSR (deg 1–5), Hill `2×2`/`3×3`/`4×4`, Gromark (base 5–26), Morse 7-stone permutations, M-94/Jefferson/Hebern, warmed Chaocipher/Wheatstone, AMSCO `w=2–8` (`p≤23`), Friedman key-alphabet boxes, Wichmann-Hill PRNG (`2²⁴` seeds), SOE poem cipher.

## Verification Standard

We treat a `0`-hit result as meaningful **only** when backed by:
1. **Planted controls:** held-out English plaintexts encrypted inside the exact target space are recovered by the solver.
2. **Shuffled-ciphertext controls (Zone 2):** randomly shuffled K4 ciphertexts are run through the same English trigram gate to confirm K4 sits inside the noise band.
3. **Independent audits:** C++ enumerators are cross-checked against independent Python implementations or alternate traversal orders.

## Open Frontiers (Help Wanted)

Please open an Issue if you have pointers, negative results, or ideas for:
1. **Double columnar transposition `w = 9–10`, `p = 13–24`** (requires stronger in-search English pruning).
2. **Multi-null / padding / masking schemes** (`≥2` nulls or position-dependent skips inside multi-stage transposition).
3. **Arbitrary `26!` alphabets & hand-worked twists** not captured by fixed STD/KA tableaux.
4. **Lesser-known primary quotes** from Jim Sanborn or Edward Scheidt constraining masking or transposition order.

## Files

- `docs/index.html` — Interactive bilingual GitHub Pages site (`EN / JP` toggle, matrix heatmap, searchable ledger)
- `data/negative_map.json` — Machine-readable structured dataset (mirrored in `docs/data/`)
- `data/negative_map.csv` — Spreadsheet-friendly export (mirrored in `docs/data/`)

## License

MIT License.
