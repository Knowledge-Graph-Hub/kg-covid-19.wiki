**Description:**  
[kg-covid-19](https://github.com/Knowledge-Graph-Hub/kg-covid-19/) is software to ingest data relevant to COVID-19/SARS-COV-2 and output a knowledge graph that can be used for machine learning or others uses to produce actionable knowledge. 

**Strategy is:**
- download data from source
- transform it into a form that [KGX](https://github.com/NCATS-Tangerine/kgx) can ingest
- load into KGX and output a knowledge graph

**To add an ingest for a new source:**
- Read [these](https://github.com/Knowledge-Graph-Hub/kg-covid-19/blob/master/CONTRIBUTING.md) instructions about how to make a pull request in github. Fork the code and set up your development environment. 
- Add a block of yaml containing the url of the file you need to download for the source (and optionally a brief description) in [download.yaml](https://github.com/Knowledge-Graph-Hub/kg-covid-19/blob/master/download.yaml) like so - each item will be downloaded when the `run.py download` command is executed:

```yaml
#
# brief comment about this source, one or more blocks with a url: (and optionally a local_name:, to avoid name collisions)
#
-
  # first file
  url: http://curefordisease.org/some_data.txt
  local_name: some_data.txt
-
  # second file
  url: http://curefordisease.org/some_more_data.txt
  local_name: some_more_data.txt
```

- Add a new sub-directory in [kg_emerging_viruses/transform_utils](https://github.com/Knowledge-Graph-Hub/kg-covid-19/tree/master/kg_emerging_viruses/transform_utils) with a unique name for your source. If the data come from a scientific paper, consider prepending the pubmed ID to the name of the source (e.g. `pmid28355270_hcov229e_a549_cells`)
- In this sub-directory, write a script that ingests the file you added above in the yaml, which will be in `data/raw/[file name without path]` and outputs data into `data/transformed/[source name]` for all nodes and edges, in either tsv or json format, formatted as described [here](https://github.com/NCATS-Tangerine/kgx/blob/master/data-preparation.md). 
- Also add the following metadata in the comments of your script: 
    - data source
    - files used
    - release version that you are ingesting
    - documentation on which fields are relevant and how they map to node and edge properties
- In `transform.py`, add a call to your script within the [`transform` method](https://github.com/Knowledge-Graph-Hub/kg-covid-19/blob/master/kg_emerging_viruses/transform.py), so that your ingest runs when the user calls `run.py transform`
