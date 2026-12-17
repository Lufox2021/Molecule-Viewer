# Organic 3D Viewer

A 3D molecule viewer for organic chemistry students. Type a molecule's name to see a rotatable model, switch between ball-and-stick and space-filling views, show R/S labels on stereocenters, and click atoms to measure bond lengths, angles and dihedral angles.

- 436 molecules are built in and load instantly. An **Organic | Inorganic** switch shows one part of the library at a time:
  - Organic: 349 common organic molecules.
  - Inorganic: 87 molecules, ions and ionic solids with experimental geometries, in five groups: VSEPR shapes (every electron-group arrangement), small molecules, polyatomic ions, acids, and ionic solids shown as crystal lattices (NaCl, CsCl, CaF₂, ZnS). Phosphoric acid, borane and carbon disulfide are listed in both.
- Formulas work too: type `H2SO4`, `SF4`, `NH4+`, `SO4 2-` or `C2H6O` (when several molecules share a formula, the viewer lists them). Formulas need capital letters for element symbols.
- Ionic compounds that aren't built in are assembled from their ions, by name or formula: `potassium nitrate`, `Ca(NO3)2`, `(NH4)2SO4`, `iron(III) oxide`, `Fe2O3`. The viewer works out the ratio of ions from their charges, names the compound (Fe2O3 → iron(III) oxide), and shows the ions side by side. Metals with more than one common charge need a Roman numeral in the name.
- Any other name is looked up on [PubChem](https://pubchem.ncbi.nlm.nih.gov/), and the 3D model is computed in the browser from PubChem's SMILES.
- Link straight to a molecule with `#name` (for example `#caffeine`) or `#cid-` plus a PubChem compound number (for example `#cid-3314`).

The whole site is the single file `index.html`. Structures are computed with a simplified force field, so measured values are close to typical experimental values but not exact.

## Lewis Structure Practice

`lewis/index.html` (live at https://lufox2021.github.io/Molecule-Viewer/lewis/) is a practice tool for general and organic chemistry students. It gives a molecule or ion's name and formula; students draw the Lewis structure (atoms, bonds, lone pairs, formal charges) and get specific feedback on electron count, octets, formal charges, expanded octets and resonance. It includes 116 problems at three levels, a Clean Up button that redraws the structure with VSEPR bond angles, a live 3D ball-and-stick model of the student's drawing, and the correct answer with all major resonance forms and a 3D model. Practice only: nothing is graded or saved.

## Lewis Structures & VSEPR Shapes

`vsepr/index.html` (live at https://lufox2021.github.io/Molecule-Viewer/vsepr/) builds on the Lewis Structure Practice page and keeps all of its features. After a correct Lewis structure (or Show answer), Step 2 opens: students click a central atom, enter its electron groups, bonding groups and lone pairs, choose the electron-group geometry and molecular shape, and get specific feedback. A correct prediction (or Show VSEPR answer) renders the correct 3D structure with the central atom highlighted and its bond angles measured. Molecules with several central atoms can be worked atom by atom. Diatomic species are left out of the problem sets, since they have no central atom.
