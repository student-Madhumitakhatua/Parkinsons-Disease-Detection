Intelligent Voice Biomarker Analysis for Parkinson’s Disease Detection Using AI & ML

An AI and Machine Learning-based research project that analyses acoustic voice biomarkers to distinguish healthy and Parkinson’s-associated voice recordings using traditional machine learning techniques.

## Project Overview

This project explores the use of traditional Machine Learning techniques to identify Parkinson’s-associated voice patterns through acoustic feature analysis.

The system extracts multiple voice biomarkers from audio recordings and uses machine learning classifiers to distinguish between healthy and Parkinson’s-associated voice recordings.

The main objective is to investigate how acoustic voice features can support non-invasive, voice-based computational screening research.

## Dataset

The project uses WAV audio recordings from two categories:

- **Healthy:** 574 recordings
- **Parkinson’s:** 560 recordings
- **Total:** 1,134 recordings

### Audio Preprocessing and Quality Control

The following dataset preparation steps were performed:

- Loaded and inspected WAV audio recordings.
- Checked audio sample rates and channel information.
- Standardized audio format to 8,000 Hz and mono.
- Checked duplicate recordings using file hashes.
- Identified and handled duplicate audio files.
- Performed audio quality checks, including clipping analysis.
- Generated an audio quality control report.

After duplicate removal, the dataset contained **567 unique recordings**:

| Class | Unique Recordings |
|---|---:|
| Healthy | 287 |
| Parkinson’s | 280 |
| **Total** | **567** |

The audio quality control report was saved as `reports/audio_quality_control.csv`.

## Feature Extraction

A total of **120 acoustic features** were extracted from the voice recordings using three feature extraction approaches.

### 1. MFCC Features — 26 Features

Mel-Frequency Cepstral Coefficients (MFCC) were extracted using Librosa.

- 13 MFCC coefficients
- Mean of each coefficient
- Standard deviation of each coefficient

Total: **26 features**

### 2. Voice Quality Features — 6 Features

Voice-quality parameters were extracted using Parselmouth.

- Mean Fundamental Frequency (F0)
- Minimum Fundamental Frequency (F0)
- Maximum Fundamental Frequency (F0)
- Mean Harmonics-to-Noise Ratio (HNR)
- Local Jitter
- Local Shimmer

Total: **6 features**

### 3. eGeMAPSv02 Features — 88 Features

The OpenSMILE library was used to extract the eGeMAPSv02 acoustic feature set.

Total: **88 functionals**

### Total Feature Summary

| Feature Group | Number of Features |
|---|---:|
| MFCC | 26 |
| Voice Quality | 6 |
| eGeMAPSv02 | 88 |
| **Total** | **120** |

## Machine Learning Models

Multiple traditional machine learning classifiers were trained and compared:

- Support Vector Machine (SVM)
- Random Forest
- XGBoost
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree

The models were evaluated to identify an effective classifier for distinguishing between the two voice-recording categories.

## Model Training and Evaluation

The extracted acoustic features were used for model training and evaluation.

The evaluation setup included:

- 80% training data
- 20% testing data
- Random state: 42
- Training samples: 453
- Testing samples: 114

Model performance was evaluated using classification accuracy.

## Results

The Random Forest classifier achieved the best reported accuracy among the evaluated traditional machine learning models.

| Metric | Result |
|---|---:|
| Best Model | Random Forest |
| Test Accuracy | **94.74%** |

These results represent preliminary recording-level evaluation and should not be interpreted as clinical diagnostic performance.

## Technologies and Libraries

- Python
- Librosa
- Parselmouth
- OpenSMILE
- NumPy
- Pandas
- Scikit-learn
- XGBoost

## Project Workflow

1. Collect healthy and Parkinson’s-associated voice recordings.
2. Load and inspect WAV audio files.
3. Perform audio preprocessing and quality control.
4. Detect duplicate recordings.
5. Extract MFCC features using Librosa.
6. Extract voice-quality features using Parselmouth.
7. Extract eGeMAPSv02 features using OpenSMILE.
8. Combine the extracted features into a 120-feature dataset.
9. Train multiple traditional machine learning classifiers.
10. Evaluate and compare model performance.
11. Identify the best-performing classifier.

## Limitations

- The current evaluation is recording-level, not subject-level.
- Independent subject-level validation has not yet been established.
- The dataset and evaluation results do not establish clinical diagnostic accuracy.
- Further testing on larger, independent datasets is required.

## Future Scope

- Evaluation using larger and independent voice datasets.
- Subject-level validation to assess generalization.
- Further investigation of acoustic biomarkers.
- Development of a more robust voice-based screening research framework.

## Disclaimer

This project is developed for academic and research purposes. It is not a medical diagnostic system and must not be used as a substitute for professional medical evaluation.
