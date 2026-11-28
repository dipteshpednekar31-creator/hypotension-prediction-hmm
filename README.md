# Prediction of Acute Hypotension using Hidden Markov Models

Group project, M.Sc. Applied Statistics & Analytics, NMIMS (mentor: Ms. Tanvi Koyande).

## Objective
Predict acute hypotensive episodes from ICU blood pressure time series.

## Data
Arterial blood pressure (MAP) for 60 patients from PhysioNet, recorded once per minute.
Training windows: the 60 minutes before onset (hypotensive) and a random
60-minute segment (control). Raw data is not included; see PhysioNet.

## Methodology
1. Feature extraction: 15 windows of 4 minutes per patient; mean, variance,
   skewness, increasing and decreasing trend (5-D vectors)
2. K-means initialisation (6 clusters, mapped to 3 hidden states with
   2 Gaussian mixtures each)
3. Baum-Welch training of two HMMs (hypotensive vs control)
4. Leave-One-Out Cross-Validation; each patient is classified by the model
   with the higher log-likelihood

## Results
- Accuracy: 81.67% (LOOCV, 60 patients)
- Hypotensive: precision 0.88, recall 0.81, F1 0.84
- Control: precision 0.73, recall 0.83, F1 0.78

## Limitations
False alarms in the control group, impulsive noise in BP signals,
and reliance on statistical features that may miss non-linear patterns.

## Tech Stack
Python, hmmlearn / NumPy / scikit-learn

## Presentation
See `docs/`.

## Team
Diptesh Pednekar, Kimaya Prabhudesai, Divya Padhi, Tanvi Padgaonkar, Lokesh Sonawane
