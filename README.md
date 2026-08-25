# MALTOSE223 Benchmark Set

Relative conformer energy benchmark set of alpha-maltose, evaluated against DLPNO-CCSD(T)/CBS(3,4) reference energies.

## References

The reference values are taken from the original publication of _Marianski, Supady, Ingram, Schneider, Baldauf_ (2017), who established DLPNO-CCSD(T)/CBS(3,4) as a benchmark-quality method for carbohydrate conformational energies.

_J. Chem. Theory Comput._, **2017**, _13_, 481-487 ([DOI](https://doi.org/10.1021/acs.jctc.6b00876)).
The geometries and reference/comparison data were taken from the Supporting Information of the original publication (see `paper.pdf` in `../glucose-maltose/`).

## Dataset Information
- **Systems**: 223 alpha-maltose conformers, giving 222 relative conformer energies with respect to the DLPNO-CCSD(T)/CBS(3,4) lowest-energy conformer, `maltose_001`.
- **Reference Level**: DLPNO-CCSD(T)/CBS(3,4) relative conformer energies in kcal/mol.
- **Geometries**: Located inside the `MALTOSE223/` folder, structured as standard `mol.xyz` files. All systems are neutral (no `.CHRG` files needed).
- **Evaluation**: The `.res` file contains relative conformer reference energies in kcal/mol. Use the `tmer2++` script to evaluate calculated energies against these references.
- **`ref.csv`**: The reaction-network reference values used for evaluation (identical content to `.res`, in the standard `reaction_id,equation,reference` format used across benchmarks).
- **`results.csv`**: The complete comparison table from the paper's Supporting Information, i.e. every method the original authors benchmarked (force fields, semiempirical methods, DFTB, and a wide range of DFT functionals), plus the `mp2cbs` level used to validate DLPNO-CCSD(T)/CBS(3,4) as the reference method. A leading `system` column maps each row to the corresponding directory under `MALTOSE223/`. **Note**: unlike `GLUCOSE205`, the `dlpno/cbs(3-4)` reference column is zeroed at `maltose_001`, while every other column in this table is zeroed at `maltose_002` (the conformer all other tested methods agree is lowest in energy). `maltose_002` is actually *lower* than `maltose_001` at the DLPNO-CCSD(T)/CBS(3,4) level by 0.40 kcal/mol (see its row in `results.csv`), so a handful of `dlpno/cbs(3-4)` reference values in `ref.csv`/`.res` are slightly negative. This mirrors the original SI table and is not an error.
The trailing `MAE`/`ME` rows are the paper's own summary statistics for each method.

## Utils

The `.list` file is created via `find MALTOSE223 -maxdepth 1 -mindepth 1 -type d | sort > .list`.
