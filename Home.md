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

Natalia presents the project plan "CSAR/MITRA WRR replacement" on the Github Canban MITRA setup for easier tracking of the project progress. The plan contains weekly tasks assigned to Wolfgang and Natalia. Natalia's part is focused on the characterization of window transmittance measurements with a goal to improve the understanding of the measurement uncertainty  and to identify ways to minimize it as well as to define conditions for the measurement procedure. The main tasks are to process the available datasets to perform the Allan deviation analysis in order to interpret noise and investigate possible drift contribution. This analysis is helpful to find the optimal period time for MITRA operation (sitch period for open and closed states) to define standard operation procedure for the instrument. The second task is to investigate the influence of varying environmental conditions such as wind, and AOD. We want to see whether we could define some conditions maybe restrictions for the MITRA measurement procedure. At the end of the project (end of May) a final report will be delivered. However, currently we have a limited number of datasets to perform the mentioned analysis (mostly data from IPCXIV and previous years). This may have affect the conclusion of the performed work. It may still be limited. 

**Natalia answers the Laurent's question confirming that further measurements are planeed in April. Wolfgang confirms that PMOD takes measurements whenever the wether it allows. He notes that in the period from mid April till the end of April the solar tracker cannot be operated because of the construction site at PMOD.**
** Peter notes that there will be uncertainty in the results due to a limited number of datasets, which can be diminished with the growing number of the collected datasets.**

Natalia emphasizes that it is important to always follow the same MITRA operation procedure. Before the measurements, the quarts window should be cleaned. Otherwise, it would be difficult to differentiate between the effect of dust deposited on the window, the instrumental drift or seasonal effect. Laurent: it should be a part of standard operation procedure. Wolfgang confirms that the window was not cleaned since the IPCXIV. The cleaning procedure is always applied if the measurements are performed simultaneously with CSAR and is a part of the standard modular procedure. For the last measurements the cleaning procedure was skipped because it takes at least half an hour or even more to take the window out of the instrument, prepare a ultrasonic bath, to conduct the cleaning, to dry properly and mount the window again on the instrument.
: 



