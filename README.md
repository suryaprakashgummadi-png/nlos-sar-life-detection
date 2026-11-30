# nlos-sar-life-detection
# NLoS SAR Life Detection — 77 GHz FMCW Raw-Data Processor

MATLAB batch processor for **non-line-of-sight (NLoS) vital-sign detection**
from real FMCW radar recordings. Reads a folder of IQ `.mat` files recorded
through different barriers (glass, wall, none, …) and estimates
**respiration rate (RR)** and **heart rate (HR)** per subject, then writes
subject-wise and group-summary CSVs.

The pipeline uses **EMD decomposition → CWT-based IMF selection → CZT / FFT
for respiration → CWT-guided MUSIC for heart rate**, with adaptive band-pass
filtering and a composite life-detection score.

## 📖 Overview

Each `.mat` recording is processed through the following stages:

1. **Load & reshape** raw IQ to a 2-D `samples × frames` matrix (auto-handles
   2-D, 3-D and 4-D array layouts; `selectedRx = 1` by default).
2. **Range-profile FFT** along fast time (Hamming window).
3. **Sliding-window target-bin tracking** using a weighted score of
   *amplitude + phase variance + spectral confidence*, with a jump penalty
   to avoid bin hopping.
4. **Phase extraction & de-trending** → chest displacement (mm).
5. **EMD** on the filtered phase → adaptive IMF selection driven by CWT
   dominant frequency, energy, and correlation with the phase signal.
6. **Respiration** — CZT (low-RR) or FFT peak search in the respiration band.
7. **Heart rate** — CWT-guided `pmusic` pseudospectrum search over 3 model
   orders, weighted by a CWT prior around the expected HR.
8. **Quality scoring** — SNR, IMF separation, method confidence, plausibility
   checks → a single **Life Score** in `[0, 1]`.

## 📂 Repository Structure
