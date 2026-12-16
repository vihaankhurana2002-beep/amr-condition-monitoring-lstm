# Condition monitoring for an autonomous mobile robot (LSTM, grey-box)

My final year project at NTU, School of Mechanical and Aerospace Engineering (AY2024/25, project C100). Done at the Schaeffler-NTU Joint Lab. Supervisor: Asst Prof Lyu Chen.

**Question:** can a small sequence model predict an AMR's motor torque from drivetrain telemetry well enough that the prediction error can flag a developing fault?

**Answer, in short:**
- Yes, under normal operating conditions: R² 0.983 on held-out data.
- Giving the model a physics-derived torque estimate adds about 4 points of R². A grey-box model beats a pure data model here.
- It does not extrapolate to an unseen high-speed regime.
- Fault detection from the residuals needs better thresholds before it is usable.

## Setup

| | |
|---|---|
| Data | 18,960 time-ordered samples from the lab's omnidirectional AMR |
| Inputs | Longitudinal force, wheel acceleration, brake torque, motor speed, current, voltage, and `mot_phy`, a torque computed from the motor's electrical and mechanical constants in earlier lab work |
| Target | Next-step motor torque (sequence-to-one regression, 20-sample window) |
| Split | Chronological 60 / 20 / 20, no shuffling, so there is no leakage across time |
| Model | 1 LSTM layer (96 units), then FC 64, ReLU, FC 1; Adam, MSE loss; MATLAB Deep Learning Toolbox |
| Metrics | RMSE, MAE, R² on the last 20% of the data |

## Results

| # | Experiment | Result (test set) | What it showed |
|---|---|---|---|
| 1 | Baseline, all 7 inputs | R² 0.983, RMSE 0.028 | The model tracks the torque closely in normal running |
| 2 | Without the physics torque | R² 0.941, RMSE 0.052 | The physics feature carries real information (grey-box > black-box) |
| 3 | Trained on noisy torque labels | R² 0.960, RMSE 0.041 | It still follows the trend; it doesn't chase the noise |
| 4 | Drop-one feature ablation | ΔR²: physics torque −0.065, brake torque −0.041, voltage −0.025; force and wheel acceleration ≈ 0, motor speed +0.010 | Force and wheel-acceleration inputs add little; they could be candidates to drop |
| 5 | Leave one speed regime out | Held-out R²: low ≈ 0.87, mid ≈ 0.95, high ≈ −0.96 | It fails on unseen high-speed / high-load data, so it needs high-speed data in training |
| 6 | Residual anomaly detection (faults injected on voltage and speed) | Residuals shift in the fault window; the pointwise z-score crosses \|z\| > 1.96 only briefly, and windowed RMS stays below its threshold | Promising signal, but the thresholds need tuning |
| 7 | 1D CNN + LSTM hybrid | R² 0.911 | The extra complexity made it worse on this data set |

![Baseline: predicted vs true torque](figures/01-baseline-all-features.png)

![Feature ablation](figures/03-feature-ablation.png)

![Held-out speed regimes](figures/04-speed-regime-holdout.png)

More charts are in [`figures/`](figures/).

## What I would do next

- Train with high-speed data, or add physics constraints in the loss, so the model holds up outside its training range.
- Calibrate the anomaly thresholds on known-fault runs, then measure false alarms and detection delay.
- Port the pipeline to Python (PyTorch) for easier deployment on the robot's onboard computer.

## Files

- [`figures/`](figures/): result charts from the report. Where the report's text and its charts differ, this README follows the charts.
- The full report is available on request.

The raw data belongs to the Schaeffler-NTU Joint Lab and is not included.
