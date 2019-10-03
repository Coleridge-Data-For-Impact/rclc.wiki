To submit an entry for the leaderboard, each team must provide a link to their public GitHub repo that includes:

  1. Code used to build their model, plus a pre-built model (may be stored in a public bucket).
  1. Code in a single [Jupyter notebook](https://jupyter.org/) used to run their model and evaluate results — referencing the [corpus](corpus.ttl) from this repo.
  1. Configuration which allows anyone to run the notebook.
  1. An open source license for the code, configuration, and subsequent models produced.
  1. A brief description of their approach.

In other words, all entries must be open source and the public may evaluate the results online.
We suggest using [Binder](https://mybinder.org/) if that fits; see the [docs](https://mybinder.readthedocs.io/en/latest/introduction.html#preparing-a-repository-for-binder) and a [tutorial](http://ivory.idyll.org/blog/2017-four-steps-five-minutes-binder.html).

The corpus is provided in both [TTL](https://www.w3.org/TR/turtle/) and [JSON-LD](https://json-ld.org/) serialization formats.
The former is more human-readable while the latter is generally more broadly usable for machines.
We provide code to convert between the two formats.

For examples of how to load the corpus files in Python, see the code toward the end of the `corpus.py` script.
The following command line loads the TTL file, then iterates through all of the relations in the graph and generates JSON-LD:

```
pip install -r requirements.txt
python corpus.py corpus.ttl
```

If you have any questions regarding the Rich Context Leaderboard or if you identify any problems in the corpus (e.g., data quality, incorrect metadata, broken links, etc.) please use the GitHub issues for this repo and pull requests to report, discuss, and resolve them.

Note that the corpus will be extended over time, with updates managed using GitHub tags and versioning. 
At each update, previous entries in the leaderboard will get re-evaluated.