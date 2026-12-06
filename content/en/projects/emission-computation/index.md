---
title: "Vehicle emission computation and test result validation"
seoTitle: "Emission computation and RDE evaluation software | Sensical"
description: "Regulatory emission and Real Driving Emissions evaluation: legislation analysis, sensor data checks, corrections and reports, in an add-in for UniPlot software."
draft: false
featured: true
weight: 7
translationKey: emissioncomputation
heroHeading: "Emission computation"
heroSubHeading: "Validated emission results, based on the legislation"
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

Vehicles and engines must prove that their emissions stay within legal limits, on the test bench and on the road. The result depends on gas analysers, flow meters and other sensors, and on a long chain of calculations defined in detail by regulatory requirements. We designed, and lead the product development of, an add-in for [UniPlot](/projects/uniplot/) that turns this analysis chain into a repeatable evaluation workflow: {{< accent >}}from the legislative text to checked data, corrected emissions and the official report{{< /accent >}}.

{{< carousel fit="contain" ratio="4/3" label="Emission computation" >}}
![Three stacked plots of a real driving emissions trip: vehicle speed through urban, rural and motorway phases, the NOx emission rate, and the distance-specific NOx falling below a dashed limit line](/images/projects/emission-computation/rde-trip-en.png "A real driving emissions trip: speed, NOx emission rate and distance-specific NOx against a limit. Synthetic data.")
![Diagram of the computation chain: sensor signals, time alignment, data checks, corrections, instantaneous emissions, trip validation, evaluation and report, with the legislation rules feeding each step](/images/projects/emission-computation/computation-chain-en.svg "The computation chain. The legislation rules feed every step.")
{{< /carousel >}}

## The challenge

Vehicle emission regulations are complex, continuously evolving procedures, and their complexity varies from one market to another. The European Real Driving Emissions rules, their evolution towards Euro 7, US EPA procedures and the Chinese regulations each define which emission parameters must be measured, how they must be aligned and corrected, how a test is validated, and how the final indicators and metrics are determined. Test teams often implement these rules in spreadsheets, one test type at a time. {{<accent>}}However, the result has to be traceable, repeatable and readily adaptable to regulatory changes.{{</accent>}}

## Legislation analysis

Before any technical implementation, the regulation has to be understood as a specification. For each regulation and amendment, we define:

+ **Calculation steps**: quantities, units of measurement and the calculation procedure.
+ **Data checks**: validation conditions for each test measurement or RDE trip, and their limitations.
+ **Variability and regional differences**: how regions, vehicle types and versions of the same regulation differ, so that one evaluation can adapt to all of them.
+ **Test cases**: cases that developers can implement and engineers can check against the regulation.

## UniPlot add-in

The UniPlot Emission Computation add-in follows the chain described by the regulations:

+ **Sensor data**: gas concentrations from the analysers, exhaust flow, vehicle and engine data, position and ambient conditions, each with its own sampling rate and delay.
+ **Time alignment**: sensor data and raw signals are synchronised to avoid spurious results.
+ **Data checks**: analyser drift and plausibility checks, missing data, and trip conditions set by the regulation.
+ **Corrections**: conversion of dry to wet concentrations, and additional regulatory corrections.
+ **Instantaneous and total emissions**: mass emission rates per pollutant, then results per trip and per phase (urban, rural, motorway), following the evaluation method set by each regulation.
+ **Reports**: test results, validity checks and data plots.

## Technical decisions

+ **Rules as data.** The regulatory parameters (limits, phase boundaries, conditions) are kept in editable tables, so a new amendment is primarily a change of data, checked against test cases, which avoids unnecessary software releases.
+ **Traceability.** Each intermediate channel is available in UniPlot, so engineers can see exactly where a result comes from and compare it with other tools.
+ **One process for several regulations.** The processing chain is shared and regional differences are isolated, which limits the impact of upcoming updates for Euro 7, EPA or China.

## Relevance to sensor development

Vehicle emission evaluation relies on sensor data processing under strict rules: delays, drift, units, missing samples and corrections decide whether a result can be trusted, and an invalid result can cost thousands of euros. We apply the same rigour to our [environmental sensor integration](/services/environmental-sensor-integration/) service.

## Contact us

To discuss an emission evaluation, a regulation to implement or a measurement chain to check, write to us at [info@sensical.es](mailto:info@sensical.es).
