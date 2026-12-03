# New Künstlichs Modelbuch (1600)

First draft containing 88 digitised grids. The edition is partly digitised.

Source record and rights: [The Metropolitan Museum of Art](https://www.metmuseum.org/art/collection/search/352225). The upstream catalogue lists the source as Public domain (Met Open Access). The CSV files preserve the available provenance and review notes.

Extracted from [Sjonabok at 95e1da9a465e](https://github.com/HiDefTextiles/Sjonabok/tree/95e1da9a465e922baab56e9cf1b975b8845d2edd). To generate gallery data, run `make gallery-data BOOKS_DIR=/path/to/sjonabok-data-jobin1600/patterns/books` from the Sjonabok checkout.

[Browse the motif gallery](https://hideftextiles.github.io/sjonabok-data-jobin1600/).

[Browse source images and licence information](images/README.md).

[Browse catalogue metadata and references](metadata/README.md).

## CEPR reconstruction matches

The [plate index](books/cepr-plate-index.csv) lists every plate in *Design Elements of Renaissance Embroidery*, vol. 1 with a `[J]` label and links visually verified matches in the 1586 and 1600 editions to their source scans. The creator label can occur several times on one plate. Each match describes the region checked. The CEPR bibliography cites Jobin witnesses from other years as well, so these correspondences establish shared designs across editions. The specific copy CEPR used for each design is unverified.

The [shape shortlist](books/cepr-shape-candidates.csv) ranks local windows by correlation after blurring and reducing the grids to about half resolution. The search samples 28 × 36 windows near Jobin labels and allows rotation, reflection, polarity changes, and scale factors of 0.8, 1, and 1.25. It searches both editions and keeps the twelve highest-scoring charts per CEPR plate before splitting the results by edition. Gallery scores describe the verified aligned excerpt. Green is 90% or above, yellow is 80–89.9%, and red is below 80%. These are similarity bands. Historical match status comes from visual review. The [retrieval check](books/cepr-shape-check.csv) uses the four previously verified excerpts in this edition.

The [wider shape search](books/cepr-shape-wide-candidates.csv) checked all 18 plates left open after the initial pass. It sampled 18 × 40, 32 × 34, and 24 × 48 cell windows around the Jobin marks. It retained up to 12 candidates per plate across both editions with scores above 77%. The plate index includes reviewed excerpt matches. When a historical grid matches more than one CEPR excerpt, its gallery card shows the highest-scoring reviewed excerpt from this pass.

The [follow-up shortlist](books/cepr-shape-followup.csv) records a focused search of the seven plates left open after the wider pass. It compares narrow and medium windows with the 1586 and 1600 grids and checks draft reads from the [1589 Clark witness](https://archive.org/details/MAB.31962000791859Images). Plate 79 has one verified floral-ribbon excerpt in both dataset editions. The six other plates remain open.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
