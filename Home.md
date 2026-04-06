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

**Meeting Minutes** NE, JK, LV, WF (minutes)

Starting next Monday, this meeting will start at 11. Natalia will send a new invite.

Natalia presents the MITRA transmittance formula.

Show plots of wind speed measurements.

**Wolfgang shares wind measurements to be used for data flagging.**

Natalia presents MITRA results for 4 IPC-XIV days, 2 different evaluation methods:
    1. Transmittance per cycle (pairwise comparison)
    2. Intervals 20 min

Jörg & Laurent prefer 1., Wolfgang prefers 2.

Natalia presents the time intervals during which valid MITRA evaluation is possible during IPC-XIV. Next step: Correlate these intervals with environmental conditions: Wind speed, SZA, AOD.

**Jörg requests a robust data processing chain to process new MITRA measurements within 1 day.**

Jane Warne of WMO has expressed interest to join these meetings. Jörg thinks we are not yet ready to involve WMO.
Laurent wants to see more data to define the optimal window moving period between 2 and 10 minutes.

**Jörg suggests to use Allan Variance for drift vs. Noise compromise.**


***

**Project Progress Meeting 2.4.2026**

**Agenda:**

1. Project plan for the preparation of the reference transition (planned activities for April - June 2026) 

2. Assessment of MITRA uncertainties: investigation of a possible correlation between wind speed and measurement uncertainty (based on the analysis of measurements collected during the IPCXIV).


Natalia Engler (minutes), Jörg Klausen, Laurent Vuilleumier, Wolfgang Finsterle, Peter Blattner

1 Natalia presents the project plan, "CSAR/MITRA WRR Replacement," on the GitHub Kanban board to facilitate tracking of the project's progress. The plan includes weekly tasks assigned to Wolfgang and Natalia. Natalia’s work is focused on the characterization of window transmittance measurements, with the aim of improving the understanding of measurement uncertainty, identifying ways to reduce it, and defining suitable conditions for the measurement procedure.

The main tasks involve processing the available datasets and performing Allan deviation analysis to interpret noise and investigate possible drift contributions. This analysis is expected to help identify the optimal cycle time for MITRA operation, including the switching periods for open and closed states, and to support the definition of a standard operating procedure for the instrument.

A second task is to investigate the influence of varying environmental conditions, such as wind and AOD. The goal is to determine whether specific conditions or restrictions should be defined for the MITRA measurement procedure.

A final report will be delivered at the end of the project, at the end of May. However, the number of datasets currently available for this analysis is limited, consisting mainly of data from IPCXIV and previous years. As a result, the conclusions of the study may also remain limited due to the small number of datasets investigated.

Peter points out that the limited number of available datasets will contribute to uncertainty in the results, although this uncertainty should decrease as more datasets are collected.

Natalia confirms, in response to Laurent’s question, that further measurements are planned for April. Wolfgang adds that PMOD carries out measurements whenever weather conditions permit. He also notes that the solar tracker will not be operational from mid-April to the end of April due to construction work at PMOD.

Natalia stresses the importance of following a consistent MITRA operating procedure. In particular, the quartz window should be cleaned before measurements. Otherwise, it becomes difficult to distinguish between the effects of dust deposition, instrumental drift, and seasonal variation. Laurent remarks that this should be included in the standard operating procedure. Wolfgang confirms that the window has not been cleaned since IPCXIV. He explains that the cleaning procedure is normally part of the standard modular procedure when measurements are performed simultaneously with CSAR, but it was skipped for the most recent measurements because it is time-consuming, requiring removal of the window, ultrasonic cleaning, drying, and reinstallation.

It is further noted that measured transmittance values and their uncertainties may be correlated on short time scales, for example due to heat transfer within the instrument, given the MITRA detector time constant of approximately 9 seconds. This correlation is not expected to apply to measurements taken on different days.

2. Natalia presents plots of the measurement uncertainties during the IPCXIV period, overlaid with measured wind speed averaged over one-minute intervals, to investigate a possible relationship. It is noted that wind speeds were very low on three of the days, remaining below 1 m/s. Based on the plots, no clear correlation between measurement uncertainty and wind speed can be identified.



