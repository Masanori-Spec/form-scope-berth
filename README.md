# FormScopeBerth

[配布ZIPをダウンロード](./FormScopeBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline helper for **page-dependent PDF Form XObjects in a deliberately narrow vector-art profile**. Convert shared forms to independent forms without changing page content or form drawings, while allocating only the necessary contextual copies. This matters when a reusable catalog stamp or panel renders different accents on different pages because its named resources come from each page's scope. Copying the form alone loses those dependencies.

The PDF Reference 1.7 §3.7.2 (Resource Dictionaries) and §4.9 (Form XObjects) describe the page-associated resource scope, legacy omission of form /Resources, and independent form resources. See [official Adobe reference](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.7old.pdf), printed pp. 153–154, 355–359. The supported input/output profile below is intentionally much narrower. An existing PDF parser (pypdf) is used; the closure solver and constrained writer are original. [pypdf ContentStream documentation](https://pypdf.readthedocs.io/en/stable/modules/generic.html#pypdf.generic.ContentStream) describes parsed operands/operators. The PDF standard is not bundled. The artwork is synthetic.

## Try it

Requires Python 3.12+, pypdf 6.21+ and Pillow 13+, Poppler `pdftoppm` and Ghostscript `gs` on PATH. The tool is local-only, has no network calls, and uses already installed dependencies. No external file is needed for the examples.

    python3 form_scope_berth.py inspect examples/catalog-source.pdf --max-forms 12
    python3 form_scope_berth.py migrate examples/catalog-source.pdf catalog-review.pdf --max-forms 12
    python3 form_scope_berth.py inspect catalog-review.pdf

Inspect prints the proposed page bindings and new form variants, including each source object's number, name-to-variant mapping, allocation breakdown and source SHA256. A restrictive cap produces HOLD with exit 3 for inspect. Migrate refuses a cap violation or unsupported PDF (exit 2) and never overwrites existing files. Output exists only after reparsing and actual Poppler/Ghostscript source/derivative raster comparison at 72 and 144 dpi. An output form can now travel with its own resources; this tool does not extract it or perform cross-document import. Inspect the report and your actual authoring application before adopting the derivative.

## How it works and what is minimal

A page-dependent form lacks /Resources. Its Do names resolve against that page's /Resources /XObject. An independent form uses its own dictionary. Every used name is resolved recursively; each new form variant is defined by (original source form ID, exact map from used name to resolved child variant). Unused names are not copied. Same source + same child closure can share one independent form even on pages with differing unrelated resources. A different context can require a separate form even when the outer form's content bytes are identical.

The call graph is acyclic and depth-bounded. Leaf forms require one copy per reachable source identity. Inductively any valid independent copy of a parent must bind each used name to an appropriate child equivalence class. Distinct maps require distinct copies; the solver emits one per such map. Thus the count is minimal under **fixed original source identity and exact named child closure**, not minimal PDF file size, general visual equivalence, or cross-object deduplication. A separately authored but geometrically identical source stays distinct. The optimizer leaves the complete uncompressed page and form content bytes unchanged, including Do names, as well as page MediaBox, form BBox and Matrix. Object IDs and dictionary serialization are rebuilt. Output drops unused resource entries and unreachable forms. It does not repair arbitrary PDFs.

The catalog example's 8 pages start with 9 original forms (8 used). The page-dependent badge needs 2 variants; the panel 4; other used source forms each 1. The derivative has 12 independent forms rather than naive per-page cloning. Two pages with identical used closures but different unused names share variants. An explicitly scoped logo uses its own fixed Mark despite page-level Mark changes. The alias example uses two page names for the same form, preserving shared identity and a clipped translated leaf. A max-forms budget of 11 intentionally holds the catalog.

## Strict supported profile / limitations

- One simple, unencrypted, classic contiguous generation-0 xref, PDF 1.2–1.7, flat page tree, no inheritance, no metadata/info, no unrecognized fields or objects. Page origin zero, width and height 1–384 pt, integer coordinates. At most 24 pages, 512 objects, 8 MB input/output, 128 input forms, 256 output variants; 16-level Do and graphics-stack bounds. Ordinary direct or indirect resource dictionaries with only XObject; every XObject must be a Form.
- One uncompressed content stream per page/Form, ASCII, q/Q, integer translation-only cm and Matrix, binary-channel DeviceRGB rg, positive single rectangle re + f, named Do. Form BBox clipping; optional absent or explicit /Resources. No strokes, text, images, arbitrary paths, transparency, ExtGState, color profiles, compression, patterns, page rotations, annotations, masks, external references, actions, tags, incremental revisions or encrypted PDFs.
- A dependent form reached beneath an explicitly resourced parent is refused (viewer resource fallback can be ambiguous); no implicit caller-scope assumptions. Missing bindings, circular references, unsupported constructs, resource/size/depth caps and render divergence refuse export.
- Renderer comparisons cover the whole raster at 72/144 dpi for both installed applications, not every display, printer, or viewer resolution. Integer geometry/closure equivalence is structural within the profile; the independent no-AA pixel oracle checks only the synthetic fixtures. No actual printer, Acrobat, real-world incoming PDF compatibility, time savings, file-size savings, customer demand or commercial validation claimed. General PDFs require a real PDF editing workflow; do not use as a sanitizer/security utility.

## Tests and files

    bash tests/verify_release.sh /path/to/new-empty-proof-folder

`tests/fixtures.py` regenerates all synthetic input PDFs. `tests/oracle.py` independently expands every named call path and verifies closure classes and lower-bound witnesses across 683 cases (35,801 paths; 8,075 variants; 5,385 pairwise distinct witnesses). `tests/native_oracle.py` checks actual Poppler/Ghostscript rendering across 10 cases, 20 PDFs and 50 source pages (1,981,440 native RGB pixel pairs). Separate per-pixel oracle checks 396,288 integer raster pixels against Poppler at 72 dpi with vector AA disabled; normally enabled AA is retained in the Poppler export gate. CLI verification exercises accepted fixtures, cap rejection, unsupported forms, no overwrite, changed-source hash preservation, actual generated independent PDF scan, and deterministic replay. `examples/` includes accepted PDFs, reports and deliberately rejected sources. `Overview.pdf` summarizes the workflow and shows raster samples. MIT license covers original software and synthetic fixture content only; third-party dependencies retain respective licenses.

Tested with Python 3.12, pypdf 6.21.4, Pillow 13.0.0, Poppler 26.05.0 and Ghostscript 10.05.1.
