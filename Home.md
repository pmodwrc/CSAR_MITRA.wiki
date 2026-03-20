**Project Progress Meeting 9.3.2026**

Natalia Engler, Jörg Klausen, Laurent Vuilleumier, Wolfgang Finsterle (minutes)

Agenda:
2) Projekt Tasks (Canban auf Github)
3) Update IPC-XIV MITRA Messungen

Laurent agrees to participate in these meetings every 2 weeks.

Wolfgang will add Laurent to the github group.

Natalia reports on new bug in the MITRA ops software.

Natalia presents MITRA results for 29th September. 2Nd order polynomial fit to open/closed MITRA measurements on Sep 29, 13.30 – 15.45. The data processing concept is identical with Wolfgang’s analysis.

Natalia concludes the transmittance on the analized time was constant 0.93031 +/- 0.00045.

Natalia will check if the temperature coefficients of the three thermistors on MITRA are still correct. The reference ratio (both sensors open) is ~0.75, which seems too far away from 1.

Jörg asks for step-by-step plots of the MITRA data processing:
    1. resitances of thermistors
    2. temperatures of the 3 MITRA sensors
    3. plot of «ratios»

Natalia will put MITRA evaluation code on github.


***

**Project Progress Meeting 16.3.2026**

Natalia Engler, Jörg Klausen, Wolfgang Finsterle (minutes)

Upon Jörgs request, **Wolfgang will distributed an agenda before the next meeting**.

The MTRA code has been uploaded to github.

Natalia was working on the validation of the MITRA evaluation for IPC-XIV: She presents her findings for October 2nd based on the thermistor coefficients determined by Wolfgang. Those coefficients are slightly different from the ones determined in 2022, which could indicate long-term drifting of the thermistors, resulting in a need to regularly calibrate them. **Wolfgang will ask the Davos Instruments (supplier of the sensors) if drifts/degradation of the thermistors is a known effect**.
Natalia found that the window transmittance depends on the data evaluation method, in particular on how many consecutive open/closed cycles are fitted simlutaneously. Evaluating each open/closed cycle separatly results in a constant transmittance 0.930394 +/- 0.000848 transmittance, while fitting ~40 minutes long periods result in a seemgly parabolic diurnal trend, although no uncertainties were given for this case. **Natalia will further analyze the validity and cause of this discrepancy**.

Jörg recommends to flag the raw data (automatically or manually) before processing to reduce the noise and outliers in the results plots.

**Natalia will present the results and the steps leading towards them for four measurement days of IPC-XIV (Sep 28, 29, Oct 2, 8) in nice and clean plots.**


***

**Project Progress Meeting 23.3.2026**

**Agenda:**

1. Results of MITRA measurements during IPCXIV.

2. Discussion of methods for calculating transmittance.


