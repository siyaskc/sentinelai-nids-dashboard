# Data

SentinelAI uses the official **NSL-KDD** dataset. The raw files are not stored in this repository.

Download `KDDTrain+.txt` (125,973 records) and `KDDTest+.txt` (22,544 records) from the
[Canadian Institute for Cybersecurity NSL-KDD page](https://www.unb.ca/cic/datasets/nsl.html)
and place them in `data/raw/`:

```
data/raw/KDDTrain+.txt
data/raw/KDDTest+.txt
```

Both files are headerless with 43 columns (41 features, an attack label and a difficulty score).
