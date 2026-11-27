# COSMOS-Web Multi-wavelength Morphology Catalog

This repository accompanies the COSMOS-Web morphology catalog of approximately 780,000 COSMOS2025 sources.

The catalog provides independent morphological measurements in four JWST/NIRCam filters:

- F115W
- F150W
- F277W
- F444W

For each filter, the release includes:

- single-Sérsic measurements;
- fixed bulge+disk decompositions;
- point-source + Sérsic-host decompositions;
- assigned parameter uncertainties;
- BIC and reduced chi-square diagnostics;
- non-parametric morphology measurements from `statmorph`.

## Repository contents

```text
.
├── README.md
├── catalog_columns.md
├── catalog_quickstart.ipynb
├── data/
│   └── cosmosweb_morphology_v1.0.fits
└── paper/
    └── cosmos_web_morphology_catalog.pdf
```

If the FITS file is distributed through a GitHub Release or an external archive instead of being committed to the repository, replace the example path above with the public download link.

## Quick start

Start with:

```text
catalog_quickstart.ipynb
```

The notebook demonstrates how to:

1. read the FITS catalog with `astropy`;
2. inspect the column structure;
3. access single-Sérsic measurements;
4. compute a model-dependent bulge-to-total ratio from the bulge+disk decomposition;
5. access the point-source + Sérsic-host decomposition;
6. work with `statmorph` measurements and quality flags;
7. make two simple diagnostic plots.

Install the minimal dependencies with:

```bash
pip install numpy matplotlib astropy
```

## Read the catalog

```python
from astropy.table import Table

cat = Table.read("data/cosmosweb_morphology_v1.0.fits")

print(len(cat))
print(cat.colnames[:20])
```

For example, the F277W single-Sérsic measurements are:

```python
mag = cat["mag_f277w_sersic"]
re  = cat["rearc_f277w_sersic"]
n   = cat["nsersic_f277w_sersic"]
q   = cat["qratio_f277w_sersic"]
```

The same naming convention is used for the other NIRCam filters.

## Model naming

| Suffix | Model |
|---|---|
| `_sersic` | single-Sérsic |
| `_bd` | bulge+disk |
| `_ps` | point-source + Sérsic host |
| `_err` | assigned parameter uncertainty |

See [`catalog_columns.md`](catalog_columns.md) for a compact description of the released columns.

## Important interpretation notes

The catalog provides a uniform set of morphology measurements rather than an automatic physical classification for every galaxy.

In particular:

- the bulge+disk decomposition assumes a fixed two-component model;
- the resulting `B/T` is model-dependent and should not automatically be interpreted as a physical bulge fraction;
- the point-source fraction traces unresolved central light within the adopted model and is not, by itself, an AGN classification;
- BIC and reduced chi-square are fitting diagnostics and should not be used alone to identify a physically preferred model;
- users should apply quality selections appropriate for their science case.

Please consult the accompanying paper before using the catalog for quantitative science.

## Data release

**Catalog:** `cosmosweb_morphology_v1.0.fits`

**Catalog download:** _add public release / DOI link here_

**Paper:** _add ADS / arXiv / journal link here_

## Citation

If you use this catalog, please cite:

- the COSMOS-Web morphology catalog paper;
- the COSMOS2025 parent catalog.

A final BibTeX entry can be added here after publication.

## License

Add the license that is appropriate for the catalog, code, and documentation before public release. If the data products follow an existing COSMOS-Web release policy, use the same policy here rather than assigning a conflicting license.
