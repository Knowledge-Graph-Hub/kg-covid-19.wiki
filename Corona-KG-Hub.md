***
## Project Information
***

**Description:**  
[Corona KG Hub](https://github.com/kg-emerging-viruses/kg-emerging-viruses) is software to ingest data relevant to COVID-19/SARS-COV-2 and output a knowledge graph that can be used for machine learning or others uses to produce actionable knowledge. 

**Strategy is:**
- download data from source
- transform it into a form that [KGX](https://github.com/NCATS-Tangerine/kgx) can ingest
- loading into KGX and output a knowledge graph

**To add an ingest for a new source:**
- Add a block of yaml containing the url of the file you need to download for the source (and optionally a brief description) in [incoming.yaml](https://github.com/kg-emerging-viruses/kg-emerging-viruses/blob/master/incoming.yaml) like so:

```yaml
    {
        # brief comment about this source
        url: http://curefordisease.org/some_data.txt
    },
```

- Add a new sub-directory in [kg_emerging_viruses/transform](https://github.com/kg-emerging-viruses/kg-emerging-viruses/tree/master/kg_emerging_viruses)
- In this sub-directory, write a script that ingests the file you added above in the yaml, which will be in `data/raw/[file name without path]` and outputs data into `data/transformed/[source name]` for all nodes and edges, in either tsv or json format, formatted as described [here](https://github.com/NCATS-Tangerine/kgx/blob/master/data-preparation.md)

