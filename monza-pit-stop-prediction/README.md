# Predicting Pit Stops in the 2022 Italian Grand Prix

CDS 303 final project (Om Trivedi). Uses FastF1 lap data from the 2022 Monza race to ask whether pit-in laps can be predicted from information known before the lap starts, and looks at the race with clustering, regression, neural networks and networks.

## Files
- `cds_303_final_project.ipynb`: the analysis notebook
- `data/f1_laps.csv`: lap data (one row per lap), see `data/README.md`
- `requirements.txt`: Python packages

## Run it
```
pip install -r requirements.txt
make report
```
This reruns the whole notebook and writes `cds_303_final_project.html`. Random seed is 303 everywhere and package versions are printed in the last cell.
