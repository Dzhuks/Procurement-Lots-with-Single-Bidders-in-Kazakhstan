# Predicting Which Procurement Lots in Kazakhstan Attract a Single Bidder

Course project for CS-UH 2220 Machine Learning by Adil Seidazymov. The notebook `project.ipynb` rebuilds the sample of price-quotation lots from 2021 to 2025, fits a historical-rate baseline, logistic regression and a small neural network, and draws every chart used in `presentation.pdf`.

The data are the Kazakhstan public-procurement supplier panel, 2021–2026 (Tursyn and Yedgenov, 2026, Zenodo, https://doi.org/10.5281/zenodo.20287526, CC BY 4.0). They are not stored in this repository because the files are larger than GitHub allows. On its first run the notebook downloads `lot_panel.parquet`, `bid_panel.zip` and `ref.zip` from Zenodo into `data/`, about 1.6 GB, and unpacks the bid panel there, which takes about 1.6 GB more. If the files are already in `data/`, it uses them.

To run it, use Python 3.13, the version it was tested with:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 project.ipynb
```

The notebook can also be opened and run cell by cell in Jupyter or VS Code with the same environment. A full run took about 5.5 minutes on an Apple-silicon Mac and used about 10 GB of memory at its peak; on a 4-core Linux machine with 16 GB of memory it took about 25 minutes. Charts are written to `figures/`.