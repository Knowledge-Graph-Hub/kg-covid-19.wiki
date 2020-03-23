## Knowledge Graph Hub concept

A Knowledge Graph Hub (KG Hub) is software to download and transform data to a central location for building knowledge graphs (KGs) from different combination of data sources, in an automated, `YAML`-driven way. The workflow is:
- download data
- transform data for each data source into two files (`edges.tsv` and `nodes.tsv`) as specified [here](https://github.com/NCATS-Tangerine/kgx/blob/master/data-preparation.md)
- load the data using [KGX](https://github.com/NCATS-Tangerine/kgx/) to produce a knowledge graph

## KG-COVID-19 project

The KG-Covid-19 project aims to be a first pass at building such a KG Hub. Output is a Knowledge Graph Hub that downloads and transforms COVID-19/SARS-COV-2 and related data and emits a knowledge graph that can be loaded into KGX and used for ML and other downstream uses. 

- [Here's](https://github.com/Knowledge-Graph-Hub/kg-covid-19/wiki/KG-COVID-19) a more detailed description, and instructions on how to help
- [Here's](https://github.com/Knowledge-Graph-Hub/kg-covid-19) the github repo for this project
