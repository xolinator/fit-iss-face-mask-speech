# fit-iss-face-mask-speech

> DSP analysis of how a face mask alters speech, with framing, DFT, frequency response and resynthesis.

## Overview
A digital-signal-processing project (course **ISS – Signals and Systems**) that measures and models how a **face mask** changes a speech signal. The notebook (`src/proj.ipynb`) frames the recordings, computes the **DFT**, estimates the mask's **frequency response**, builds a filter from it and **resynthesizes** masked-sounding audio from clean audio. Recorded and generated audio is in `audio/`.

## Tech
Python (NumPy, SciPy, Matplotlib), Jupyter.

## Run
```sh
jupyter notebook src/proj.ipynb
```

---

*Coursework from FIT VUT / BUT Brno — Faculty of Information Technology. Author: Oliver Golec (`xgolec00`).*
