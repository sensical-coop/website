---
title: "UniPlot: product management for engineering data analysis software"
seoTitle: "UniPlot: product management of engineering software | Sensical"
description: "Product management, integrations and data workflows for UniPlot, a data analysis, plotting and reporting application for test and simulation engineers."
draft: false
featured: true
weight: 6
translationKey: uniplot
heroHeading: "UniPlot"
heroSubHeading: "Product management of a data analysis software for test and simulation engineers"
client: "ENORISE"
year: "2020–2026"
services:
- engineeringproductmanagement
related_projects:
- emissioncomputation
labels:
- "Engineering software"
- "Product management"
- "Test data"
image: "/images/projects/uniplot/engine-map-en.png"
# The cover is a plot on white: keep the plain black banner
heroImage: false
---

[UniPlot](https://www.uniplot.com) is a Windows application for visualising, analysing and reporting engineering data. Test-bench and simulation engineers use UniPlot to load measurements from several file formats and databases, build 2D and 3D diagrams, compute new channels, and produce test reports in shareable office formats such as PDF, PowerPoint or Word. [Adrien Laveau](/about/#adrien-laveau), co-founder of Sensical, is UniPlot's product manager for its publisher, ENORISE, and is responsible for the development of the product and its ecosystem, from the roadmap to the documentation.

{{< carousel fit="contain" ratio="4/3" label="UniPlot" >}}
![Two diagrams of an engine efficiency map over engine speed and torque: a contour map with labelled isolines on the left and the same map as a coloured 3D surface on the right](/images/projects/uniplot/engine-map-en.png "An engine efficiency map as a contour plot and a 3D surface, created in UniPlot from synthetic data.")
![Diagram: measurement files, test-data databases, test benches and simulation tools feed UniPlot, where data is imported, computed with formulas, plotted in templates and automated in sequences, to produce PDF, PowerPoint, Word and Excel reports](/images/projects/uniplot/uniplot-workflow-en.svg "From data sources to reports: where UniPlot sits in an engineering workflow.")
![Three stacked plots of a real driving emissions trip: vehicle speed, NOx emission rate, and distance-specific NOx compared with a limit](/images/projects/emission-computation/rde-trip-en.png "An emission evaluation built with UniPlot, synthetic data. See the emission computation project.")
{{< /carousel >}}

## UniPlot

UniPlot has been developed over many years and is used in demanding fields: engine and powertrain testing, emissions, battery testing and simulation. Its users rely on calculations and report templates refined over years, and expect every release to remain compatible with them. At the same time, new feature requests keep arriving: new data formats and bus protocols, regulatory changes in how results are computed, integrations with test systems and simulation tools, and customer-specific reports. {{<accent>}}Our work keeps a complex, long-lived product evolving without breaking compatibility for the engineers who use it.{{</accent>}}

## Our contribution

+ **Development roadmap and software releases**: collecting user requests, consolidating input from support channels and partners, prioritising them on a development roadmap, specifying features with acceptance criteria, and preparing releases with the development team.
+ **From custom requests to product features**: deciding which customer requests become core features, licensable add-ins or project scripts, and scoping them into work packages.
+ **Domain add-ins**: product ownership of add-ins for specific engineering tasks, such as the [emission computation](/projects/emission-computation/) add-in.
+ **Integrations**: concepts and requirements for connecting UniPlot to test automation systems, simulation software used as a data source, and ASAM ODS test-data databases, through launch, command-line and URL workflows, COM and reusable analysis sequences.
+ **Customer workflows**: studying how engineering teams evaluate their data, often in spreadsheets, and rebuilding it as formula libraries, report templates and automated sequences, validated against their previous results.
+ **Licensing and deployment**: turning the product's licensing models into software behaviour and deployment that administrators can manage, consistent with the licence terms.
+ **Support and quality**: indicators for the service desk and the backlog, and investigation of user questions with the developers.
+ **Documentation and enablement**: documentation, training courses, videos, webinars, trade fairs, brochures and the renewal of the product website.

## Technical decisions

+ **Automated sequences.** A sequence of reusable analysis steps, started from another application or the command line, lets an engineer automate a report without writing code, and lets partners integrate UniPlot without a deep plugin.
+ **Keep the engineer's calculations.** When a team moves to UniPlot, its existing formulas and report layouts are reproduced first and validated against old results, before anything else is added.
+ **Rules as data.** Where calculations follow external rules, such as emission regulations, the rules are kept in editable tables so they can be updated without a new software release.

## Results

Years of work on UniPlot are the basis of our [product management](/services/engineering-software-product-management/) service: we know how engineers work with their data, and how to turn that into software they can rely on.

## Contact us

To talk about your engineering software or your data workflow, write to us at [info@sensical.es](mailto:info@sensical.es).
