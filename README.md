# QRQuietReceipt

[配布ZIPをダウンロード](./QRQuietReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline proof-sheet check for QR symbol pixels, quiet zone and robust cut rectangles.**

A printed label contains the correct QR data when scanned in a proof image. But its crop keeps only three modules of blank border, or a nominal four-module border is reduced by uncertain trimming. A decoder may still read that image; this does not establish that the artwork meets the required quiet zone. Conversely, a geometrically intact symbol may encode the wrong token or fail on a specific scanner.

QRQuietReceipt takes a declared, monochrome QR reference matrix and an existing binary proof sheet. It independently checks exact symbol pixels, mandatory white boundary, and crop feasibility under bounded edge error. With several labels, it finds the minimum permitted cut-plan modification while keeping outward trim envelopes disjoint. An optional actual ZBar consumer checks the intended synthetic token in each cropped raster without reporting unexpected decoded contents. It does not regenerate or edit the sheet's QR pixels.

日本語: README.ja.md. MIT. Main auditor: Python 3.10+ standard library, no internet or install. Optional native scan: installed ZBar shared library (tested 0.23.93 on Linux); optional lossless PNG conversion: existing Pillow. Synthetic reference generation in tests uses installed libqrencode 4.1.1. Tests include fixed synthetic matrices for pure verification. No external service, real payload, account or payment is used.

## Quick trial

From the extracted ZIP:

    python qr_quiet.py examples/01-quiet-expand/sheet.pbm examples/01-quiet-expand/contract.json --out my-review
    python qr_quiet.py examples/01-quiet-expand/sheet.pbm my-review/repaired-contract.json --native-check --out native-review

The first example has a tight crop but the intact reference and enough white area on the proof sheet. The candidate is geometrically invalid, even if a scanner can read the QR. The repair expands the allowed rectangle to keep at least four modules of blank border even on the worst inward cut. Re-auditing the chosen rectangle returns already_matches.

Exit status:
- 0: geometry already matches or a feasible repair is found, and if native scan was requested, all selected diagnostic scans exactly matched.
- 2: blocked (no permitted geometric plan).
- 3: indeterminate (search cap).
- 4: geometry is feasible but one or more selected native diagnostic scans failed/returned extra or wrong token. The geometric output is retained **for review only**.
- 1: input/operational error.

The output path must not exist. Source PBM and contract remain unchanged. stdout and receipt.json give the same JSON.

## Input workflow

1. Use only non-sensitive synthetic or test tokens. Do not use actual credentials, login/payment QR codes, personal details, URLs or secrets. The app never resolves codes, opens links or makes network requests.
2. Supply a trusted canonical binary PBM P4 sheet. The narrowly supported format is literal header P4 LF, then 'width height' LF, then packed rows with MSB first and zero unused row padding bits; dimensions 1..1024 each. No comments, extra bytes or noncanonical header. Bit 1 is black, bit 0 white. The ordinary audit does not use image thresholds or scaling.
3. For a truly binary PNG (mode 1, L or RGB; exact black/white pixels, no transparency, single frame), optional preparation preserves pixels and emits a canonical PBM and SHA-256:

       python prepare.py png proof.png proof.pbm

   This needs installed Pillow. Nonbinary/colored/palette/alpha/animated PNG, other formats, oversize inputs and overwrite are rejected; no automatic thresholding.
4. Supply an authoritative Model 2 module matrix from the approved reference, not the candidate artwork being judged. Optional extractor for a separate trusted canonical PBM, where geometry is known:

       python prepare.py reference trusted-reference.pbm --left 36 --top 36 --pitch 4 --version 1

   It checks uniform pixels per module and outputs the matrix and the source reference fingerprint. Copy the symbol object into the contract and set left/top/pitch to the actual candidate placement while keeping the approved matrix content. This extractor is not a QR encoder/decoder and does not validate format information/parity. Do not extract a reference from the same unapproved candidate just to make it pass.
5. Specify the sheet SHA-256 in page_sha256, and the 0-based, half-open crop rectangles that are actually permissible for the cutter. The candidate must be in that allowed list. Preserve any registration marks, label text or other business-required areas by allowing only acceptable rectangles; the app has no knowledge of them.

## Contract schema 1

See examples/01-quiet-expand/contract.json.

- schema = integer 1, page_sha256 = exact SHA-256 of input PBM bytes.
- labels: 1..10 objects with unique case-insensitive ASCII token id (1..32 of letters/digits/underscore/hyphen).
- symbol: left, top integers, pitch (1..12 pixels per module), matrix (21,25,...,57 rows and columns of binary character strings, Model 2 version 1..10). The symbol box is [left,top,left+pitch*modules,top+pitch*modules).
- expected_token: ASCII letters/digits/underscore/hyphen, 1..64 chars, explicitly non-sensitive. Only the optional native decoder uses its value as the intended payload; no URLs or arbitrary text.
- trim: integer 0..16 pixels, maximum independent signed error on each of the four nominal cut edges.
- candidate: [left,top,right,bottom] half-open nonempty rectangle fully inside the page. allowed: 1..12 distinct such rectangles including candidate.
- Contract <=512 KiB, PBM <=140,000 bytes. Unknown/duplicate JSON fields or invalid data are rejected.

The reference matrix size is checked, but no bit-level QR format/version/BCH/Reed-Solomon verification is implemented. The matrix must come from trusted reference evidence. The actual ZBar scan can reveal a wrong payload but cannot prove full print conformance.

## Audit and exact repair objective

Each source symbol is compared at the pixel level to its expanded reference matrix, counting mismatched modules/pixels and reporting a first witness. The required ring is the symbol bounding rectangle enlarged by **four full modules** on every side. The four disjoint bands (top/bottom include corners, left/right cover the symbol-height interval) must be completely white and fully inside the proof sheet. Ink, clipped/different symbol, an out-of-sheet ring or overlapping declared symbols cannot be fixed by changing cut rectangles. No pixel is painted, cleared or re-encoded.

For each nominal rectangle:
- Its inward worst-case envelope is each edge moved inward by trim pixels. That rectangle must contain the entire required quiet-zone box.
- Its outward worst-case envelope is each edge moved outward by trim pixels. It must remain wholly on the page and not intersect any other declared symbol.
- All simultaneously selected outward envelopes must be disjoint; touching half-open edges is allowed. This conservatively covers independent signed error on every cut edge. It does not model sheet warp, rotation, cutter correlation, bleed, adhesive, stretching, ink spread or real printer variation.

Options that fail local checks are excluded. Among remaining simultaneous nonoverlapping assignments, exact bounded search minimizes:
1. number of changed label rectangles compared with candidate;
2. total absolute displacement of the four rectangle edges in pixels;
3. deterministic ascending rectangle tuples in label-ID order.

A current valid plan is already optimal (zero edits). Otherwise the product of counts of locally valid options must be <=100,000. Search prunes overlapping envelopes and branches that cannot improve the first two costs. If no plan exists, blocked. If the product is larger, indeterminate, not an infeasibility claim. Options are enumerated by the user; this is not freeform packing or global optimum outside the list.

## Output and real native scan

receipt.json records per-label exact reference mismatch, quiet band ink count and first ink coordinate, both trim envelopes and symbol margins, locally valid/invalid options, current collisions, search statistics and chosen geometry. For feasible geometry:

- cuts.csv: old/selected rectangles and inward/outward boxes.
- repaired-contract.json: candidate positions updated to selected rectangles, **original matrices, tokens, allowed choices and page hash unchanged**.
- label-ID-nominal.pbm / inward.pbm / outward.pbm: actual rectangular pixel subsets, no scaling or extra border.

With --native-check, actual installed ZBar scans the nominal, fully inward and fully outward candidate diagnostic crops, then the corresponding selected crops. An empty/out-of-page crop is explicitly skipped. A native sample is exact only when one QR symbol is reported and its bytes equal expected_token. Unexpected payload bytes are never included in reports (only counts). These three diagnostic crops are not every mixed cut-error configuration; the geometry bound covers all independently permitted errors but scanner success is only measured on these three crops. The QR-only scanner may not find every undeclared or duplicate symbol. The pure geometric proof cannot identify arbitrary undeclared codes or nearby layout marks outside required rings. Inspect the artwork and test the actual printer/reader.

If any selected native diagnostic crop does not yield the single expected token, exit 4 and repair_all_exact=false. Geometry artifacts remain a geometric proposal, not approval. If no feasible geometry, no proposed crop export is created. Native ZBar results on the current bad layout cannot turn a geometric failure into a pass. Three synthetic warning cases (wrong intended token, undeclared extra QR, and a single-pixel module raster that ZBar did not decode) show why this separate gate matters.

## Included examples

- 01-quiet-expand, 02-trim-only: fix insufficient blank border or trim allowance.
- 03-corner-ink, 04-pixel-damage, 05-symbol-clipped, 06-quiet-clipped: static artwork defects, cut change cannot solve.
- 07-outer-boundary: nominal within page but outward error could leave it.
- 08-trim-collision, 09-overlap-repair, 10-locked-overlap: simultaneous crop constraints; nominal touching can fail after tolerance.
- 11-edge-minimum: smallest permitted edge displacement for a changed label.
- 12-foreign-symbol: outward crop hits another declared symbol.
- 13-wrong-token, 14-undeclared-extra-symbol, 15-payload-mismatch, 16-one-pixel-module: actual scanner warnings despite valid geometry.
- 17-version-10: larger matrix.
- 19-empty-inward: current inward crop has no positive area, explicitly skipped by scanner.
- 35-search-cap: bounded search returns unknown.
- 36-max-page: 1024×1024, version 10, pitch 12, trim 8; geometry and actual ZBar diagnostics verified.

## Primary sources and distinction

- DENSO WAVE, determining code area: https://www.qrcode.com/en/howto/code.html (QR quiet-area sizing and module pitch).
- DENSO WAVE, versions: https://www.qrcode.com/en/about/version.html (Model 2 symbol sizes).
- GS1 2D barcode retail implementation: https://ref.gs1.org/guidelines/2d-in-retail/ (four X-dimensions of quiet zone, print/read considerations). This tool checks only the stated raster quiet-zone geometry, not the complete GS1 specification or retail conformance.
- GS1 2D verification guideline: https://ref.gs1.org/guidelines/barcode-verification/2D/ (quiet zone and verification context).
- Libqrencode API: https://github.com/fukuchi/libqrencode/blob/master/qrencode.h (synthetic bitmap references); ZBar example: https://github.com/ZBar/ZBar/blob/master/examples/scan_image.c (actual raster scanner).
- Portable bitmap format: https://netpbm.sourceforge.net/doc/pbm.html (P4 row bit order; this app deliberately accepts only a canonical subset).

Libqrencode provides encoding/renderable bit matrices; ZBar provides decoding. The additional workflow here is verifying an existing sheet against a trusted matrix, retaining the required quiet zone under trim uncertainty, jointly selecting permissible nonoverlapping cuts and distinguishing native decoding from the geometry proof. The inspected Masanori-Spec/stripe-receipt compares planned EAN-13 number, visible text and rendered bars in PDF; QRQuietReceipt instead checks two-dimensional QR geometry, cut tolerance and simultaneous crop planning. PressGauge checks placed image dimensions/angle in delivered PDFs; Sheet Patch compares already-imposed duplex sheets; LabelRebase carries QGIS placement labels. These differ from this exact cut-selection workflow. No exhaustive market or novelty claim.

## Validation

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/preparation.py

The last script needs Pillow; the full oracle additionally needs installed libqrencode/ZBar. To regenerate CLI examples, move the included examples folder aside in a separate fresh extraction and run python -B tests/fixtures.py (requires Pillow/ZBar). This also reads every emitted PBM independently using Pillow and scans the actual cropped pixels. See verification/*.json and VERIFICATION.md.

No physical print run, scanner hardware, smartphone, commercial print grade (ISO/IEC 15415), retail compliance, color/contrast, anti-aliased or photographed input, arbitrary QR validity, Micro QR/rMQR, distorted geometry, actual QR secrets, actual user workflows, production scale, Windows/macOS native scanner or customer demand has been verified.
