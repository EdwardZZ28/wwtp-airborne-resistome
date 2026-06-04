# wwtp-airborne-resistome

Airborne antibiotic resistance at a municipal WWTP: a low-cost 3D-printed active
air sampler, cross-compartment metagenomics, and transmission-risk profiling.
Reanalysis underlying Chapter 4 of the thesis.

## Compartments
Biosolids-zone air — GFair (glass fibre), PVair (PVDF), BOair (commercial ACD-200);
effluent-discharge air — Waterair; effluent water — Water.
Single day, one deployment per configuration (proof of concept).

## Pipeline
fastp -> metaSPAdes -> RGI/CARD + ARGs-OAP v3.2.4 (ARGs) ->
geNomad (plasmid/virus) + IntegronFinder (integrons) ->
MetaBAT2 + CheckM + GTDB-Tk (MAGs) -> Kraken2/Bracken (taxonomy).
Risk: adapted three-level framework (MGE association + WHO priority pathogen).

## Layout
- scripts/  matplotlib figure scripts (data hard-coded from final analysis)
- figures/  generated figures (PNG + PDF)

## Figures
4.3 richness (observed + rarefied) · 4.4 plasmid/virus ARG fractions ·
4.5 ARG-integron co-localisation (observed vs expected, Fisher) ·
4.6 ARG sequence overlap (overlap coefficient) ·
4.7 transmission-risk stratification · 4.8 ARG host identification (cascade)
