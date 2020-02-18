## Installation

To install the Python library dependencies:

```
pip install -r requirements.txt
python3 -m spacy download en_core_web_sm
```


## Download Parsed PDFs

The `bin/download_s3.py` script provides example code for downloading
PDF files (open access publications) and JSON files (extracted text)
from the public S3 bucket.


## Collecting Open Access PDFs

**For those on the NYU-CI team who update the corpus:**

Download the corpus PDFs and other resource files:

```
python bin/download_resources.py --logger errors.txt
```

The PDF files get stored in the `resources/pub/pdf` subdirectory.


## Extracting text from PDFs 

We use `Parsr` to extract text and JSON from research publications. The quickest way to install and run the Parsr API is through the [docker image](https://hub.docker.com/r/axarev/parsr): 
```
docker pull axarev/parsr
```
To run the API, issue:
```
docker run -p 3001:3001 axarev/parsr
```
 _-- The advanced guide is available [here](https://github.com/axa-group/Parsr). --_ 

Then run the `parsr.py` script to extract text and JSON from the PDF files:
```
python bin/parsr.py localhost:3001
```

The outputs will be saved in `json` and `text` folders. It might be quite time-consuming though. Please be patient.


## Upload PDF/JSON/TXT files

**For those on the NYU-CI team who update the corpus:**

First, you need to have your `.aws` directory configured with keys, etc.

Then upload to the public S3 bucket:

  - PDF files (open access publications)
  - JSON files (semi-structured extracted text)
  - TXT files (raw text)

```
python bin/upload_s3.py
```


## S3 Bucket Specs

View the public AWS S3 Bucket `richcontext` online:

 - <https://richcontext.s3.us-east-2.amazonaws.com/>
 - <https://s3.console.aws.amazon.com/s3/buckets/richcontext/corpus_docs/>

The directory structure of the public S3 bucket is similar to the
directory structure used for resources in this repo:

```
- richcontext
  - corpus_docs
    - pub
      - pdf
      - json
      - txt
```


## Caveats

Known issues when running this script on the v0.1.5 corpus file:

 - `unable to download publication pdf files embedded in an HTML page`  
(for example: on epdf links in `onlinelibrary.wiley.com`, `reader.elsevier.com`)

kudos:
[@philipskokoh](https://github.com/philipskokoh), 
[@srand525](https://github.com/srand525),
[@JasonZhangzy1757](https://github.com/JasonZhangzy1757)