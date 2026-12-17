# Data

`f1_laps.csv` is included in this folder. It holds one row per lap for the 2022 Italian Grand Prix (Monza): 971 laps, 31 columns, 20 drivers.

It was made with the FastF1 package:

```python
import fastf1
session = fastf1.get_session(2022, "Monza", "R")
session.load()
laps = session.laps
laps.to_csv("data/f1_laps.csv", index=False)
```

The notebook only needs the csv, so FastF1 is not required to rerun it.
