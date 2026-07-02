# BOM Extractor — Tier A + Tier B + Folder Fallback

End-to-end aerospace drawing BOM extractor for Honeywell-style drawings.

## What it does

1. **Tier A** — extracts parts list, materials, and notes from PDF page 1
2. **Tier B** — extracts L/W/T dimensions for FAB1-FAB7 sub-assemblies from master PDF detail pages using zone navigation
3. **Folder fallback** — for parts NOT in the master PDF, looks up per-part drawing folders and extracts dimensions from those images
4. **Excel export** — merges everything into a hierarchical Excel with:
   - Hierarchical S.No (1, 1.X, 1.X.1)
   - Length/Width/Thick columns populated for all parts with available dims
   - Notes column with full material spec descriptions
   - REMARKS showing zones, confidence flags, review notes, and dimension source

## Pipeline

```
                                    ┌── Tier B (FAB1-7 from master PDF)
                                    │
PDF page 1 → OCR → Tier A → bom.json├── Folder fallback (other parts)
                                    │
                                    └── Excel exporter → demo_output.xlsx
```

## Setup

```powershell
pip install paddlepaddle paddleocr pymupdf opencv-python numpy openpyxl anthropic boto3

# Anthropic direct (recommended)
$env:ANTHROPIC_API_KEY = "sk-ant-..."

# Or AWS Bedrock
aws configure
```

## Running the full pipeline

```powershell
# Step 1: OCR page 1 (one-time per PDF)
python paddle_ocr.py 70040081-7.pdf --engine paddleocr -o page1_tokens.json

# Step 2: Run the full pipeline
python -m app.scripts.run_full_pipeline `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root part_folders `
    -o demo_output.xlsx
```

The pipeline automatically:
1. Runs Tier A → produces `bom.json`
2. Runs Tier B for FAB1-7 → produces `fab_all7_dims.json`
3. For each remaining part with a matching folder in `part_folders/`,
   runs folder fallback → produces `folder_dims.json`
4. Merges all dimensions and generates Excel

## Folder structure for per-part drawings

```
part_folders/
    70040539-2 -MC+ SM -6/
        70040539-2 -MC+ SM -6 -Page 1.png
        70040539-2 -MC+ SM -6 -Page 2.png
        ...
    70040540-2 .../
        ...
```

Folder name must start with the part number. The script looks for `.png`/`.jpg` files inside.

## Run individual stages

```powershell
# Tier A only
python -m app.scripts.extract_bom --tokens page1_tokens.json -o bom.json

# Tier B only
python -m app.scripts.extract_fab1_fab2 --pdf 70040081-7.pdf -o fab_all7_dims.json

# Folder fallback for one part
python -m app.scripts.extract_folder_dims `
    --part 70040539-2 `
    --nomenclature "SHIELD, FIRE" `
    --folder-root part_folders `
    -o folder_dims.json

# Excel from multiple dimension files
python -m app.scripts.export_excel bom.json `
    --dimensions fab_all7_dims.json `
    --dimensions folder_dims.json `
    -o demo_output.xlsx
```

## Material shape taxonomy

The folder-fallback extractor uses these shape rules (from engineering taxonomy):

| Shape | Dimensions |
|-------|-----------|
| Ring | OD × ID × Thickness |
| Tube/Pipe | OD × ID × Length |
| Sheet/Plate | Length × Width × Thickness |
| Bushing | OD × ID × Length |
| Bracket/Clip | Length × Width × Thickness |
| Bellmouth | OD × ID × Height |
| Fitting | OD × ID × Length |
| Shield | Length × Width × Thickness |

Shape is auto-inferred from the BOM nomenclature (e.g. "SHIELD, FIRE" → Shield).

## Tier B per-FAB geometry

| FAB | Geometry | Formulas |
|-----|----------|----------|
| FAB1 | FULL_RING (qty=1) | L=ID, W=OD, T=axial height |
| FAB2 | ARC_SEGMENT (qty=4) | L=2×R_outer, W=R_outer-R_inner, T=STOCK |
| FAB3 | SHEET | L=length callout, W=width callout, T=STOCK |
| FAB4/5 | BUSHING | L=axial length, W=OD, T=ID |
| FAB6/7 | SHEET (heat shield) | L=length callout, W=width callout, T=STOCK |

## Cost & accuracy

- Per FAB: ~$0.04 (Stage 1 + Stage 2 + optional Stage 3)
- Per folder part: ~$0.05 (5 pages at once)
- Total drawing (7 FABs + 5 folder parts): ~$0.50
- Accuracy on drawing-literal values: ~98% (within 2% of customer values for 14/21 FAB dimensions)
- Time: 3-5 minutes per drawing

## Known limitations

1. Customer-convention values (rounding, stock-size lookups) may differ from drawing-literal — flagged in REMARKS.
2. Bought-standard parts (NAS/MS/AN/CR/KN prefixes) don't have detail drawings; not extracted.
3. Tier A is tuned for Honeywell drawings; other OEM page-1 layouts need per-family config.

## Files

```
app/
  scripts/
    extract_bom.py            — Tier A
    extract_fab1_fab2.py      — Tier B (FAB1-FAB7)
    extract_folder_dims.py    — Folder fallback (per-part folders)
    run_full_pipeline.py      — Orchestrates Tier A → Tier B → folder → Excel
    export_excel.py           — Excel writer (Notes column, multi-dim support)
    extract_bom.py            — alias
paddle_ocr.py                 — OCR for page 1
aws_bedrock_setup.py          — Bedrock setup verifier
```

## Senior-engineer reasoning framework

For per-part folder extraction (`extract_folder_dims.py`), the system uses a
structured 4-step reasoning framework based on senior aerospace manufacturing
engineer methodology:

### Step 1 — Identify part type
Read the title block, confirm drawing number, identify part family.

### Step 2 — Identify drawing type
Classify as Sheet Metal / Machined / Weldment / Casting.

### Step 3 — List all OVERALL envelope dimensions
**Explicitly exclude:**
- Hole diameters (e.g. Ø .250 THRU)
- Radii (R prefix, fillets, edge breaks)
- Chamfers (e.g. .025 × 45°)
- Bend reliefs
- Tolerance values (±.XXX)
- Reference dims in parentheses (unless they are the envelope itself)

### Step 4 — Determine L, W, T
- **Length** = longest overall dimension
- **Width** = second longest overall dimension
- **Thickness** = stock thickness (sheet metal) or appropriate per shape rules

This framework lives in `app/scripts/senior_engineer_prompt.py` and is used
automatically by the folder extractor.

The model emits its reasoning per step in the JSON output, so every dimension
is auditable. You can inspect `folder_dims.json` to see exactly which dimension
was picked for L/W/T and why.

---

## Inference backends

The extractors support three inference backends, selectable via `--backend`:

### Anthropic (default — recommended)

```powershell
$env:ANTHROPIC_API_KEY = "sk-ant-..."
python -m app.scripts.run_full_pipeline `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root part_folders `
    -o demo_output.xlsx
```

- Best accuracy on engineering drawing extraction
- ~$0.30 per drawing
- Cloud-based

### AWS Bedrock

```powershell
aws configure   # or set up SSO
python -m app.scripts.run_full_pipeline `
    --backend bedrock `
    --aws-region us-west-2 `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root part_folders `
    -o demo_output.xlsx
```

- Same accuracy as Anthropic direct (same Claude model)
- Uses AWS account billing
- Model ID is auto-prefixed (us./eu./apac.) based on region

### Ollama (local VLM)

```powershell
# In one terminal:
ollama serve
ollama pull qwen2.5vl:7b

# In another terminal:
python -m app.scripts.run_full_pipeline `
    --backend ollama `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root part_folders `
    -o demo_output.xlsx
```

- **Runs locally — no cloud dependency, no per-call cost**
- **Accuracy is lower than Claude.** Expect ~5-10 of 21 dimensions matching
  customer values vs Claude's 14/21. 7B local VLMs are weaker at:
    - Reading fine decimals on dense drawings
    - Multi-step spatial reasoning (e.g. "balloon 4 → leader line → section view")
    - Producing long well-formed JSON
- Speed depends on GPU. CPU-only mode is 30-60s per page; GPU is 5-15s per page.
- Default model: `qwen2.5vl:7b`. Override with `--model llava:13b` or similar.
- Default URL: `http://localhost:11434`. Override with `--ollama-url`.

### Comparing backends

To test Ollama quality on your data, run the same part twice:

```powershell
# Claude
python -m app.scripts.extract_folder_dims `
    --part 70040539-2 --nomenclature "SHIELD, FIRE" `
    --folder-root part_folders -o dims_claude.json

# Ollama
python -m app.scripts.extract_folder_dims `
    --backend ollama `
    --part 70040539-2 --nomenclature "SHIELD, FIRE" `
    --folder-root part_folders -o dims_ollama.json
```

Then compare the `lwt_estimate` values in each JSON.

---

## Troubleshooting Ollama

### "400 Bad Request" from Ollama

The most common cause is sending too many high-resolution images for the model's
context window. The extractor auto-limits to 2 images when Ollama is detected,
but you can also tune further:

```powershell
# Try with smaller context window + single image
python -m app.scripts.extract_folder_dims `
    --backend ollama `
    --ollama-num-ctx 8192 `
    --max-pages 1 `
    --part 70040539-2 `
    --nomenclature "SHIELD, FIRE" `
    --folder-root part_folders `
    -o test_ollama.json
```

Or disable format=json (some Ollama VLM builds reject this option):

```powershell
python -m app.scripts.extract_folder_dims `
    --backend ollama `
    --ollama-no-json-format `
    --max-pages 1 `
    --part 70040539-2 `
    --nomenclature "SHIELD, FIRE" `
    --folder-root part_folders `
    -o test_ollama.json
```

The output JSON includes `_http_status` and `_http_body` fields when Ollama
returns an HTTP error, so you can see exactly what Ollama complained about.

### Diagnosing image count limit

To find your maximum image count, start at 1 and work up:

```powershell
# Start with 1
python -m app.scripts.extract_folder_dims --backend ollama --max-pages 1 ...

# If that works, try 2
python -m app.scripts.extract_folder_dims --backend ollama --max-pages 2 ...
```

When the request succeeds, the JSON will contain extracted dimensions. When it
fails, you'll see `_http_status: 400` in `raw_response`.

---

## Demo-day workflow (June 2026)

The full pipeline from PDF to demo-ready Excel + customer comparison:

```powershell
# 1. OCR page 1 (one-time per PDF)
python paddle_ocr.py 70040081-7.pdf --engine paddleocr -o page1_tokens.json

# 2. Run the full pipeline (Tier A + Tier B + folder fallback + Excel)
python -m app.scripts.run_full_pipeline `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root part_folders `
    -o demo_output.xlsx

# 3. Add customer comparison sheet
python -m app.scripts.compare_to_customer `
    demo_output.xlsx `
    --customer-xlsx 'RFQ-0237_417206___HW_Duct_Assy_Excel_1.xlsx'

# 4. Open Excel — has 2 sheets: "BOM" and "Compare to Customer"
start demo_output.xlsx
```

## For client PDFs we haven't seen before

The `extract_page1_defensive.py` script always produces SOME serialized output,
even if the layout differs from Honeywell's:

```powershell
python -m app.scripts.extract_page1_defensive client_drawing.pdf -o page1_data.json
```

Returns one of four statuses:
- `complete` — Tier A succeeded, full parts list extracted
- `partial`  — Title block + notes parsed, parts list layout unknown
- `tokens_only` — OCR succeeded but no structure inferred
- `failed` — Even OCR failed

In all cases, raw OCR tokens are included for downstream review.

## Batch folder extraction (when you upload new part folders)

```powershell
python -m app.scripts.run_folder_batch `
    --folder-root part_folders `
    --parts 70040479-1:BOLT 70040160-2:SUPPORT_LATCH_PIN 70040540-2:SHIELD,FIRE `
    -o folder_dims_new.json

# Then regenerate Excel with the new dims:
python -m app.scripts.export_excel bom.json `
    --dimensions fab_all7_dims.json `
    --dimensions folder_dims.json `
    --dimensions folder_dims_new.json `
    -o demo_output.xlsx
```

## Engineering rules in the senior-engineer prompt

The folder extractor uses these engineering-derived rules:

| Part type | Rule |
|-----------|------|
| Headed fasteners (bolts, screws, rivets) | L = head thickness + body length |
| Curved sheet metal | Report drawing L/W AND developed arc length as `alt_length_in` |
| "2X N" callouts | Quantity, not multiplier — read N as the dimension |
| Flanged bushings | If drawing axial length < 0.150", customer may use next-stock-size |

---

## Assembly drawings with child parts

Some parts in the BOM are actually small assemblies. Their dedicated folder
contains drawings that show multiple constituent parts (balloons + parts list).
The customer expects these children to appear as `1.X.Y` rows beneath the
parent in the Excel.

To handle this, use `--detect-children`:

```powershell
python -m app.scripts.extract_folder_dims `
    --part 70040275-1 `
    --nomenclature "BRACKET ASSY" `
    --folder-root part_folders `
    --detect-children `
    -o folder_dims_275.json
```

The output JSON will include a `children` array. When you generate the Excel
with this JSON as a `--dimensions` input, child parts render hierarchically:

```
1.12     70040275-1    BRACKET ASSY              190.25 × 76.2 × 1.02 mm
1.12.1   70040275-2    Bracket Machined Block    127.0 × 63.5 × 19.05 mm
1.12.2   70040275-3    Bushing Flanged           12.7 × 9.53 × 6.35 mm
```

The detection works by asking the model to:
1. Identify balloon callouts (numbered circles with leader lines)
2. Cross-reference balloons with the drawing's parts-list table
3. Extract dimensions for each child using the senior-engineer 4-step framework

Cost: ~2× a normal folder-fallback extraction (one pass for parent dims, one
pass for child detection + their dims).

**Limitation:** Child detection only fires if the drawing actually contains
balloons and a parts-list table. For single-part drawings (most folders),
this pass returns `is_assembly: false, children: []` and falls back to
parent-only extraction.

---

## Full-pipeline workflow with auto folder discovery (June 2026)

### Step 1: DRY RUN first (no API cost)

Always run discovery BEFORE the real extraction to see what folders match
and estimate cost:

```powershell
python -m app.scripts.discover_part_folders `
    --bom bom.json `
    --folder-root sample_pdfs\70040081-7 `
    -o discovery_report.json
```

This prints:
- Every part in the BOM with whether a folder was found
- Folders that DIDN'T match any BOM part (orphans)
- Estimated cost ($) for the full extraction
- Which folders will auto-trigger assembly child-detection

### Step 2: Run the full pipeline

Once the discovery report looks right:

```powershell
python -m app.scripts.run_full_pipeline `
    --tokens page1_tokens.json `
    --pdf sample_pdfs\70040081-7.pdf `
    --folder-root sample_pdfs\70040081-7 `
    --detect-children auto `
    -o demo_output.xlsx
```

The `--detect-children auto` flag (the default) means:
- Folders with "Assy" / "Assembly" in their name get child detection automatically
- Other folders (e.g. `-MC-` machined components) get simple single-part extraction
- No need to specify per-part flags

### Step 3: Add the customer comparison sheet

```powershell
python -m app.scripts.compare_to_customer `
    demo_output.xlsx `
    --customer-xlsx "RFQ-0237_417206___HW_Duct_Assy_Excel_1.xlsx"
```

The final Excel will have two sheets: BOM (with hierarchical rows including
1.X.Y children for assemblies) and Compare to Customer (auditable diff).

## Folder naming conventions recognized

The discovery and folder-matching logic tolerate these patterns:
- `<PART_NUMBER>-<suffix>` (e.g. `70040539-2 -MC+ SM -6`)
- `<PART_NUMBER> -Assy-<N>` → auto-triggers child detection
- `<PART_NUMBER> -Assy-<N> (<Description>)` → auto-triggers child detection
- `<PART_NUMBER> -MC-<N>` → simple single-part extraction
- Whitespace variations and case differences are tolerated for matching

---

## Universal extractor (format-agnostic) — for any OEM drawing

The Honeywell-tuned Tier A extractor (`extract_bom.py`) is fast and accurate
but **only works on Honeywell page-1 layouts**. For drawings from other
organizations (ISRO, Boeing, Spirit, Airbus, etc.), use the new universal
extractor which uses vision-based extraction on any layout.

### Accepts ANY input type

```powershell
# Single PDF
python -m app.scripts.universal_extractor SS411-05-03010301-000.pdf `
    --backend bedrock --aws-region us-west-2 `
    -o isro_bom.json

# Single image (PNG, JPG, etc.)
python -m app.scripts.universal_extractor drawing.png `
    --backend bedrock --aws-region us-west-2 `
    -o bom.json

# Zip containing multiple PDFs / images
python -m app.scripts.universal_extractor multi_part_assembly.zip `
    --backend bedrock --aws-region us-west-2 `
    -o bom.json
```

### Then run the rest of the pipeline normally

```powershell
# Generate Excel from the universal bom.json
python -m app.scripts.export_excel isro_bom.json -o isro_demo.xlsx

# (Optional) Compare to a customer reference Excel
python -m app.scripts.compare_to_customer isro_demo.xlsx `
    --customer-xlsx "customer_isro.xlsx"
```

### What it extracts

| Rule | Status |
|------|--------|
| Rule 1: PDF / image / zip input | ✓ auto-dispatched |
| Rule 2: Page-1 → parts list with serial numbers | ✓ |
| Rule 3a: Part-number → matching candidate filename | ✓ |
| Rule 3b: Zone "G3-2" → page 2 | ✓ |
| Rule 3c: "Sheet N" text → page N | ✓ |
| Rule 4: Notes referenced by serial → text + material lookup | ✓ |
| Rule 5: Recursive extraction of sub-parts | ✓ via existing `--detect-children` |
| Rule 6: Title / DWG / Part / Qty / Parts list / Measurements | ✓ |
| Rule 7: Dual-unit display (in + mm) | ✓ in Excel exporter |

### Honeywell extraction unchanged

Both extractors coexist. Use `extract_bom.py` for Honeywell (tuned, fast),
and `universal_extractor.py` for any other OEM format.

### Cost

Per drawing: ~$0.05 with Bedrock Claude (one VLM call). Same as folder
fallback. About 20-30 seconds per drawing.

### Limitation

For full per-part dimension extraction on a new OEM (e.g. ISRO sub-parts),
you'd still need per-family Tier B configs OR run folder-fallback on each
sub-part folder if you have separate drawings for them. Universal page-1
extraction gives you the BOM scaffold; full dimensioning is per-family work.

