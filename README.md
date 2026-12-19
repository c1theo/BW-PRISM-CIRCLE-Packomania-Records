# BW-PRISM-CIRCLE — 559 Verified Packomania Equal Circle Packing Improvements

**Author:** Theo Coleman (BespokeWorks AI)  
**Method:** `BW-PRISM-CIRCLE` (defect-targeted basin-hopping + sparse-neighbor trust-region sequential linear programming)  
**Verification:** Independent 50-digit `decimal.Decimal` arithmetic (conservative `ROUND_FLOOR` / `ROUND_CEILING` bounds, zero overlaps, strict container containment), strictly improving **both** the exact published Packomania `.txt` coordinates and the published 12-digit table by `> +1.0e-12` (`>= +1` ULP at 12 decimal places).

> *Note: This repository contains only the 559 verified public `.pck` coordinate files and verification manifest in Packomania's official `.pck` submission format. The `BW-PRISM-CIRCLE` solver engine remains proprietary commercial IP of BespokeWorks AI.*

## Breakdown by Geometry (559 Total Unique Improvements)
- **`cci`** (Equal Circles in a Unit Circle, $N \in [243, 1494]$): **293** new records (up to `+5.300e-06` on `cci901`)
- **`csq`** (Equal Circles in a Unit Square, $N \in [172, 1380]$): **147** new records (up to `+5.076e-06` on `csq541`)
- **`chx`** (Equal Circles in a Flat-Top Regular Hexagon, $N \in [20, 1045]$): **109** new records (up to `+6.169e-06` on `chx477`)
- **`crt`** (Equal Circles in a Unit Isosceles Right Triangle, $N \in [20, 299]$): **9** new records (up to `+4.737e-08` on `crt287`)
- **`csc`** (Equal Circles in an Upper Unit Semicircle, $N \in [20, 250]$): **1** new record (`csc186`, `+7.912e-10`)

## Top 10 Breakthroughs
| Instance | Previous Exact `.txt` $r$ | New Certified $r$ (16d) | Improvement | +ULPs @ 12d |
| :--- | ---: | ---: | ---: | ---: |
| `chx477` | `0.0389147361325367` | **`0.0389209051873881`** | `+6.169e-06` | `+6,169,053` |
| `cci901` | `0.0310234663631036` | **`0.0310287664982341`** | `+5.300e-06` | `+5,300,134` |
| `csq541` | `0.0225645413498906` | **`0.0225696169055399`** | `+5.076e-06` | `+5,075,556` |
| `chx489` | `0.0384624214274275` | **`0.0384665207792897`** | `+4.099e-06` | `+4,099,350` |
| `chx392` | `0.0431887474269500` | **`0.0431927675780187`** | `+4.020e-06` | `+4,020,150` |
| `chx426` | `0.0411856639244069` | **`0.0411893813436312`** | `+3.717e-06` | `+3,717,419` |
| `chx463` | `0.0397552474974386` | **`0.0397588141478376`** | `+3.567e-06` | `+3,566,650` |
| `cci771` | `0.0334898534307736` | **`0.0334932462809798`** | `+3.393e-06` | `+3,392,849` |
| `csq921` | `0.0174482927465743` | **`0.0174515486096736`** | `+3.256e-06` | `+3,255,863` |
| `chx1045` | `0.0265157721205000` | **`0.0265185868107383`** | `+2.815e-06` | `+2,814,689` |

See the **Releases** tab for the single-file `.zip` archive (`packomania_559_WRs_pck_TheoColeman_BespokeWorksAI.zip`, 5.48 MB) containing all 559 `.pck` files in the root directory.