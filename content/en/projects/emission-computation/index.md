---
title: "Vehicle emission computation and test results validation"
seoTitle: "Emission computation and RDE evaluation software | Sensical"
description: "Regulatory emission and Real Driving Emissions evaluation: legislation analysis, sensor data checks, corrections and reports, in an add-in for UniPlot software."
draft: false
featured: true
weight: 7
translationKey: emissioncomputation
heroHeading: "Emission computation"
heroSubHeading: "Legislation-based validated emission results"
client: "ENORISE (UniPlot add-in)"
year: "2020–2026"
services:
- iotdataworkflows
- engineeringproductmanagement
- environmentaldatacollection
related_projects:
- uniplot
labels:
- "Emissions"
- "Legislation"
- "Sensor data"
image: "/images/projects/emission-computation/rde-trip-en.png"
# The cover is a plot on white: keep the plain black banner
heroImage: false
---

Vehicles and engines must prove that their emissions stay within legal limits, on the test bench and on the road. The result depends on gas analysers, flow meters and other sensors, and on a long chain of calculations that is defined, in detail, by regulatory requirements. We designed, and lead the product development of, an add-in for [UniPlot](/projects/uniplot/) that turns this analysis chain into a repeatable evaluation workflow: {{< accent >}}from the legislative text to checked data, corrected emissions and the official report{{< /accent >}}.

{{< carousel fit="contain" ratio="4/3" label="Emission computation" >}}
![Three stacked plots of a real driving emissions trip: vehicle speed through urban, rural and motorway phases, the NOx emission rate, and the distance-specific NOx falling below a dashed limit line](/images/projects/emission-computation/rde-trip-en.png "A real driving emissions trip: speed, NOx emission rate and distance-specific NOx against a limit. Synthetic data.")
![Diagram of the computation chain: sensor signals, time alignment, data checks, corrections, instantaneous emissions, trip validation, evaluation and report, with the legislation rules feeding each step](/images/projects/emission-computation/computation-chain-en.svg "The computation chain. The legislation rules feed every step.")
{{< /carousel >}}

## The challenge

Vehicle emission regulations are complex and continuously evolving procedures, with different degrees of complexity depending on the market. The European Real Driving Emissions rules, their evolution towards Euro 7, US EPA procedures, and the Chinese regulations each define several emissions parameters to be measured, how they need to be aligned and corrected, the test validation process, and the procedure to determine the final indicators and metrics. Test teams often implement these rules in spreadsheets, one test type at a time. {{<accent>}}However, the result has to be traceable, repeatable, and readily adaptable upon regulatory modifications.{{</accent>}}

## Legislation analysis

Prior any technical implementation, the regulation has to be understood as a specification. For each regulation and amendment we:

+ **Calculation steps**:  quantities and units of measurements, and calculation procedure.
+ **Data checks**: validation conditions for each test measurement or RDE trip, and their limitations.
+ **Variability and regional differences**: variability among regions, vehicle types and versions of the same regulation, to support adaptability.
+ **Test case definition**: which developers can implement and engineers can check against the regulation.

## Uniplot add-in

Uniplot Emission Computation add-in follows the following chain, as the regulations describes:

+ **Sensor data**: gas concentrations from the analysers, exhaust flow, vehicle and engine data, position and ambient conditions, each with its own sampling rate and delay.
+ **Time alignment**: sensor data and raw signals are synchronised, to avoid spurious results.
+ **Data checks**: analyser drift and plausibility checks, missing data, and trip conditions set by the regulation.
+ **Corrections**: conversion of dry to wet concentrations, and additional regulatory corrections.
+ **Instantaneous and total emissions**: per-pollutant mass emission rates, results per trip and per phase (urban, rural, motorway), following pertinent evaluation methods as indicated on the regulation.
+ **Reports**: containing test results, validity checks and data plots.

## Technical decisions

+ **Rules as data** The regulatory parameters (limits, phase boundaries, conditions) are kept in editable tables, so a new amendment is primarily a change of data, which can be checked against test cases, avoiding unnecessary software releases.
+ **Traceability.** Each intermediate channel is available in UniPlot, allowing engineers to see exactly where a result comes from, and compare it with other tools.
+ **One single process for several regulations.** A shared processing chain, introducing isolated differences among regions, reducing the impact of upcoming updates such as Euro 7, EPA or China self-contained.

## Relevance to sensor development

Vehicle emission evaluation relays on sensor data processing under severe rules: delays, drift, units, missing samples and corrections decide whether a result can be trusted, costing thousands of euros otherwise. The same strictness is applied to our [environmental sensor integration](/services/environmental-sensor-integration/) services.

## Contact us

To discuss an emission evaluation, a regulation to implement or a measurement chain to check, write to us at [info@sensical.es](mailto:info@sensical.es).
