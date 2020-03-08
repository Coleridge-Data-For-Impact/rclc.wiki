The [corpus](https://github.com/Coleridge-Initiative/rclc/blob/master/corpus.ttl) for this machine learning competition provides a graph of research publications linked with their datasets in that research plus other metadata.
This uses the [ADRF vocabulary](https://github.com/Coleridge-Initiative/adrf-onto/wiki/Vocabulary) based on [DCAT](https://www.w3.org/TR/vocab-dcat/), etc.

The corpus is provided in both [TTL](https://www.w3.org/TR/turtle/) and [JSON-LD](https://json-ld.org/) serialization formats.
The former is more human-readable and can have axioms applied for consistency checking, while the latter is generally more usable for machines.
It takes about two lines of Python to convert between the two formats.

## Entity Definitions

Entities in the graph each have a `title` field and an `id` (a generated [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)), and as much as possible they are uniquely identified by [*persistent identifiers*](https://en.wikipedia.org/wiki/Persistent_identifier).
These linked data annotations have been verified by domain experts.

| entity | persistent identifier | required fields | optional fields | notes |
|---|---|---|---|---|
| _dataset_ | [ADRF vocab ID](https://github.com/Coleridge-Initiative/adrf-onto/wiki/Vocabulary#Dataset) | `id`, `title`, `provider` | `doi`, `url`, `alt_title` (list), `description`, `date` | &nbsp; |
| _provider_ | [ROR](https://ror.org/) | `id`, `title` | `ror`, `url`, `description` | &nbsp; |
| _publication_ | [DOI](https://www.doi.org/) | `id`, `title`, `datasets` (list), `journal` | `doi`, `url`, `pdf` (open access URL) | open access PDFs are downloaded and provided in a [public S3 bucket](https://github.com/Coleridge-Initiative/rclc/wiki/Downloading-Resource-Files) |
| _journal_ | [ISSN](http://www.issn.org/) | `id`, `titles` (list), `issn` (list) | `url` | first element in `titles` list is the [ISO 4](https://en.wikipedia.org/wiki/ISO_4) standard abbreviation; first element in `issn` list is the [linking ISSN](https://www.issn.org/understanding-the-issn/assignment-rules/the-issn-l-for-publications-on-multiple-media/) |
| _author_ | [ORCID](https://orcid.org/) | `id`, `title` | `orcid`, `url` | &nbsp; |
| _topic_ | [madsrdf:Authority](http://id.loc.gov/ontologies/madsrdf/v1.html#c_Authority)  | `label` | &nbsp; | &nbsp; |


## Usage

For examples of how to read and write the corpus files in Python -- both in TTL and JSON-LD formats -- see the `write_corpus()` method in the [`gen_ttl.py`](https://github.com/Coleridge-Initiative/RCGraph/blob/master/gen_ttl.py) script.

The corpus will be extended over time, with updates managed using GitHub tags and versioning. 
After each update, previous entries in the leaderboard will get re-evaluated.

Note that names in the `dct:alternative` field are merely informational -- what our human annotators have encountered when reading PDFs to identify dataset references manually.
For the purposes of the competition the ML models don't need to use them in any way.