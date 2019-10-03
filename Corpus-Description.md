The [corpus](https://github.com/Coleridge-Initiative/rclc/blob/master/corpus.ttl) for this machine learning competition provides a graph of research publications linked with their datasets, which is serialized in [TTL format](https://www.w3.org/TR/turtle/).
This uses the [ADRF vocabulary](https://github.com/Coleridge-Initiative/adrf-onto/wiki/Vocabulary), which in turn is based on [DCAT](https://www.w3.org/TR/vocab-dcat/), etc.

Each publication has properties for *uuid*, *title*, *journal*, an optional *doi*, plus a URL for an *open access pdf* – plus, a list of datasets used in that research. 
Each dataset has properties for *uuid*, *name*, and *provider*.

These linked data annotations have been verified by domain experts.

The corpus is provided in both [TTL](https://www.w3.org/TR/turtle/) and [JSON-LD](https://json-ld.org/) serialization formats.
The former is more human-readable while the latter is generally more broadly usable for machines.
We provide code to convert between the two formats.

For examples of how to load the corpus files in Python, see the code toward the end of the `corpus.py` script.
The following command line loads the TTL file, then iterates through all of the relations in the graph and generates JSON-LD:

```
pip install -r requirements.txt
python corpus.py corpus.ttl
```

Note that the corpus will be extended over time, with updates managed using GitHub tags and versioning. 
At each update, previous entries in the leaderboard will get re-evaluated.