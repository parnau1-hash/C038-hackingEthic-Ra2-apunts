# PR1 · C038 — Llibres de teoria per RA

Llibres d'ajuda del projecte PR1 del mòdul C038 (MP22, Ciberseguretat i hacking ètic), CFGS ASIX, perfil Ciberseguretat, curs 2026-2027.

| RA | Llibre (professorat) | Resum (alumnat) | Versió |
|---|---|---|---|
| RA2 · Analitza la seguretat aplicant les tècniques d'una possible amenaça | [PR1_C038_RA2_Teoria_v3.pdf](RA2/PR1_C038_RA2_Teoria_v3.pdf) | [RESUM_RA2_alumnat.md](RA2/RESUM_RA2_alumnat.md) | v3 · 9/12/2026 |

Al PR1 de C038 només s'avalua la RA2.

**Llibre total (recull obert):** [PR1_C038_Llibre_total.pdf](PR1_C038_Llibre_total.pdf). Recull totes les RA fetes i continuarà obert fins que hi hagi totes les RA del curs.

## Avaluació

- Rúbrica oficial: cada criteri es puntua de 0 a 3.
- Nota de la RA = punts / màxim × 10. Nota del projecte = mitjana de les RA, totes amb el mateix pes. L'Extra suma, amb un màxim de 10.

## Regenerar els PDF

```bash
pip install reportlab pypdf
python3 eines/gen_ra2.py RA2/PR1_C038_RA2_Teoria_vN.pdf
python3 eines/gen_total.py PR1_C038_Llibre_total.pdf "RA2|Analitza la seguretat aplicant les tècniques d'una possible amenaça|RA2/PR1_C038_RA2_Teoria_vN.pdf"
```

Les versions anteriors es conserven a l'historial de git.
