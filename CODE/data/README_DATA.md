Place the FER-2013 CSV file here as `fer2013.csv`.

It is not included in this project (large file, separate license).
Download it from Kaggle: "Challenges in Representation Learning:
Facial Expression Recognition Challenge" and place the file at:

    data/fer2013.csv

Two formats are supported (auto-detected by src/utils.py):
  - Combined release:  columns emotion, pixels, Usage
  - Kaggle train.csv:  columns emotion, pixels (no Usage column)

A small bundled real sample, `sample_fer2013_for_testing.csv` (70 rows,
10 per class), is included in this folder so you can smoke-test your
local setup before running the full training job — see the README's
"How to Train" section.

Files train_split.csv / val_split.csv / test_split.csv are generated
automatically here the first time you run train_emotion.py.
