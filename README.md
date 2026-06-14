# Supporting Dossier — Proof of Achievements

A single, self-contained PDF for the **"Proof of Achievements"** field of the
nomination Google Form for **Durgesh Kumar Legha** — *Best Graduating Student
Award (All-Rounder's Medal), 2026*.

It is built from one source file, **`main.tex`**, and produces:

1. **Cover** page.
2. **Index of Achievements** — every achievement (45 items in 8 sections),
   each carrying one or more clickable `P#` badges.
3. **Proofs appendix** — one entry per proof (`P1 … P51`), each captioned and
   carrying a **"↩ Back to Index"** link.

Click a `P#` badge in the Index to jump to its proof page; click *Back to
Index* on a proof page to return to the **exact** item you came from.

---

## How to compile

**Overleaf (recommended, easiest)**
1. Upload `main.tex` and the `proofs/` folder.
2. Menu → *Settings* → **Compiler: pdfLaTeX**.
3. Click **Recompile**. (Overleaf runs the needed passes for you.)

**Locally** (TeX Live / MiKTeX)
```bash
pdflatex main.tex
pdflatex main.tex      # run twice so all links/anchors resolve
```

The font is **Times New Roman** (via the `newtx` package, standard on
Overleaf). If an environment lacks `newtx`, open `main.tex` and, in the *FONT*
block, comment the two `newtx` lines and uncomment `\usepackage{mathptmx}`.

---

## How to add your proofs (later)

Put each proof in the **`proofs/`** folder, named after its tag:

```
proofs/P1.pdf      proofs/P2.png      proofs/P3.jpg      …      proofs/P51.*
```

* Accepted: `.pdf`, `.png`, `.jpg`, `.jpeg` (the loader tries them in that order).
* **PDF proofs are multi-page aware:** the first page appears under the caption
  band and any further pages follow automatically, each with a *Back to Index*
  button — so a 2-page letter (e.g. the VC recommendation) is shown in full.
  Image proofs (`png`/`jpg`) are single-page.
* You **do not edit `main.tex`** — just drop the file in and recompile. Any
  proof not yet added keeps showing a tidy *"proof to be attached"* placeholder,
  so the document always compiles.

A short copy of these instructions also lives in `proofs/README.txt`.

### Optional / "if available" proofs
`P38` (AGNEE '25 fashion show), `P46` (Kabaddi auction) and `P49` (Swimming)
are optional. If you have no proof, you may delete that `\proofpage{…}` line and
the matching `\plink{…}` badge in the Index.

---

## Editing personal details

The cover details (name, roll no., CGPA, email, phone, LinkedIn) are defined
once near the top of `main.tex` under *PERSONAL DETAILS*. CGPA is set to `8.27`
on the cover (edit the `\CGPA` line if it ever needs changing).

---

## Files

| File | Purpose |
|------|---------|
| `main.tex` | The document source (edit text/links here). |
| `proofs/`  | Drop your proof images/PDFs here (`P1.* … P51.*`). |
| `main.pdf` | A compiled preview (with placeholders) for quick reference. |
