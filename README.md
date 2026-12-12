# Mechanism-Guided Machine Learning for Water Quality Prediction in Data-Scarce Watersheds

Research code supplement for the 2026 3rd BTS-I2C submission. Run commands from the extracted paper_ieee_code directory. The seven modules under experiments are the paper workflows. The four notebooks document related explorations and are optional. No deployment service, account credentials or raw measurements are bundled.

## 1. Recreate the paper figures without downloading raw data

Use Python 3.13 in a fresh environment. The core versions describe the revision environment. The historical training environment was not locked.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python site_means.py
python figures.py
```

The first calculation uses only the standard library. Expect a pooled local-mean R² of 0.857 and an other-stream mean R² of −2.713. The plotting script writes three PDFs to figures/. Figure 1 uses the nitrate summary in aggregate/. Figure 2 uses predictor counts from audit.py, recorded in figures.py. Figure 3 uses aggregate/sample_efficiency_curve.csv. These are fixed manuscript summaries. Experiment reruns write separately to output/ and do not silently replace the figure inputs.

## 2. Acquire inputs

Run only the steps for the endpoints you need. Downloads can change over time. Use a clean folder for new pulls. The original state builders can overwrite their CSVs. The new download helper leaves existing files intact.

### Big Sioux River and CAMELS-Chem-DO

```sh
python download.py discharge
python download.py nitrate
python download.py camels
```

The first two commands request daily means for [USGS station 06481000](https://waterdata.usgs.gov/monitoring-location/USGS-06481000/) from January 2000 through August 1, 2026. Parameter 00060 is discharge in cubic feet per second. The historical nitrate field uses 99133, in situ nitrate plus nitrite as nitrogen in mg/L. The model ignores approval flags. The third command converts the [CAMELS-Chem-DO workbook](https://github.com/WeiZhiWater/CAMELS-Chem-DO-dataset) to CSV. These retrieval helpers were added for this supplement.

### Bacterial indicator targets

```sh
python data/SouthDakota/build_sd_ecoli_dataset.py
python data/Ohio/build_oh_ecoli_dataset.py
```

These are the archived Water Quality Portal builders. Ohio also queries a legacy NWIS daily service. Availability, returned fields and row counts may change. The scripts create raw and complete paired tables, including a variant without discharge, under their respective state directories. They were not live-tested for this release.

### Required local files for the remaining analyses

The default input directory is data/. Set WQ_DATA_DIR to an absolute alternative directory for the experiment modules and audits. Downloaders always write under the extracted data/ directory. Do not point the analyses at an unrelated or stale Parquet cache.

- Duck River. Supply data/DuckRiver/ecoli_paired_dataset.csv. The 402-row Tennessee source table is excluded along with other raw inputs. No original extraction script was found for this table. The archived model loader uses log_turbidity, conductance_us_cm, month, temp_c, log_discharge, log_ecoli and ecoli_exceed_410. See experiments/ecoli_transfer.py for exact fields. The state builders do not recreate Duck River.
- Arsenic and uranium. Supply data/SiouxData/resultphyschem.csv from the [Water Quality Portal](https://www.waterqualitydata.us/portal_userguide/) physical and chemical results export for South Dakota. Include all reporting agencies, arsenic, uranium and the names and units in the two metal loaders. The original query and export date were not retained. The [OGLALAST listing](https://www.waterqualitydata.us/provider/STORET/OGLALAST/) identifies the agency subset only. The first model run creates resultphyschem_slim.parquet beside the CSV. Use a separate input directory for each snapshot. The attribution check requires the original CSV.
- Vermont. Obtain the project workbooks separately. The experiment loaders expect the following paths under data/Vermont data/. Turbidity uses the discharge and water quality files plus the South Dakota raw paired table.

```text
Lab results/daily samples.xlsx
potash/Potash Discharge.xlsx
potash/Potash Spectra.xlsx
potash/Potash water quality parameters.xlsx
hungerford/Discharge Hungerford.xlsx
hungerford/Spectra Hungerford.xlsx
hungerford/Hungerford_EXO_Data.xlsx
```

## 3. Run the experiments independently

Use the commands below after preparing the indicated inputs. Figures and result tables are written under output/. Reruns can replace earlier results.

| Command | Required data | Analysis |
|---|---|---|
| python -m experiments.flux_hybrid | Big Sioux daily series | Rating curve, residual and load-regularized network |
| python -m experiments.nutrient_hybrid | Vermont and CAMELS | Spectral nitrate estimates |
| python -m experiments.turbidity_transfer | Vermont and South Dakota paired raw | Local fits and pooling |
| python -m experiments.ecoli_transfer | Duck River and both state targets | Source fits, alignment and Ohio learning curve |
| python -m experiments.ecoli_domain_shift | Same three bacterial datasets | Feature distribution diagnostics |
| python -m experiments.heavy_metal | Statewide chemistry | Arsenic classification and regression |
| python -m experiments.multi_metal | Statewide chemistry | Single and joint metal regression |
| python audit.py | Statewide chemistry | Grouped arsenic predictions and 2,000 paired site resamples |
| python check_source.py | Full statewide CSV | Verify agency identifiers and date range |
| python audit.py --nitrate | Vermont and CAMELS | Optional exploratory refit, outside the paper results |

Use OMP_NUM_THREADS=1 and MPLBACKEND=Agg for a single-thread OpenMP configuration and headless plotting. The archived scripts retain exploratory diagnostics and original variable names. Refer to the revised manuscript for interpretation. The fixed-setting nitrate audit does not perform nested model selection. The pH interaction is entirely missing in the study snapshot. The arsenic interval holds fitted predictions fixed.

## 4. Optional notebooks

Install requirements-notebooks.txt and run jupyter lab from the package directory. Open the notebooks in their original folders. Notebook outputs and execution metadata were cleared. Model publishing, local API calls, package changes and Drive mounting were disabled in the review copies.

- notebooks/sioux_wq_models.ipynb explores the statewide chemistry export.
- notebooks/swq_experiments.ipynb requires a separate data/SWQ_Samples.csv.
- notebooks/aquaclime_model_template.ipynb demonstrates the experimental model workflow.
- water_quality_generator.ipynb is a historical Colab exploration. It depends on separate source tables, Colab paths and legacy synthesis packages including SDV and tab_ddpm. It is provided for inspection and needs a separate compatible environment. Do not run its historical package setup in the paper environment.

## Verification and limits

The public daily downloads returned 9,700 discharge rows and 1,085 nitrate rows. CAMELS returned 120,630 records. On the fresh daily series, load R² rounded to 0.604 for the rating curve, 0.586 for residual correction and −0.330 for the network (historical value −0.328). Sixteen discharge values differed from the historical file. We have not isolated the cause of the network difference. The nitrate benchmark and the three figures were checked from the aggregate summaries. Full historical retraining and execution of the exploratory notebooks were not performed for this package.
