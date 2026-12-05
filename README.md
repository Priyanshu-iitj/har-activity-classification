# Human Activity Recognition from Wearable Sensors

Multi-class classification of 12 physical activities using
multivariate time-series data (23 sensor channels, 250 samples per window).

## Dataset
- Source: Kaggle competition (course project, CSL2010 IML)
- 5 subjects for training, 3 unseen subjects for testing
- 12 classes: standing, sitting, lying, walking, climbing stairs,
  waist bends, arm elevation, knees bending, cycling, jogging,
  running, jump front back

## Approach
- Feature extraction: [kaunse features nikale]
- Models tried: [jaise ExtraTrees, RandomForest, SVC]
- Final model: [kaunsa aur kyu]

## Validation
- [StratifiedKFold ya jo bhi use kiya]
- Subject IDs available nahi the, isliye subject-wise validation
  possible nahi tha.

## Results
- Validation accuracy: [X]%
- Kaggle private leaderboard: [score / rank]

## Tech Stack
Python, NumPy, Pandas, scikit-learn, Matplotlib

## How to Run
1. Dataset Kaggle competition page se download karo
2. `pip install numpy pandas scikit-learn matplotlib`
3. Notebook kholke cells run karo
