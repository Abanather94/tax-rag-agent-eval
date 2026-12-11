# Tax RAG: IRS document search

A notebook that searches five public IRS publications and cites the publication and page.

## In plain English

Tax answers should come from the official publication, and they should say which page. This project downloads five IRS publications and turns each page into searchable text. You ask a question in the notebook. It returns the closest passages, each labeled with the publication and the page. It does not write the tax answer yet. It finds the pages a person would read.

## What works today

- Downloads five public IRS PDFs: Publication 17, 501, 596, 970, and 526.
- Saves a source record with the title, the IRS URL, and the download date.
- Reads each PDF page by page and keeps the page number.
- Removes the IRS proof header so printer markup is not searched as tax text.
- Splits each page into overlapping chunks of about 800 characters.
- Keyword search (TF-IDF) returns the top 5 chunks with a publication and page citation.
- Vector search uses the local embedding model `all-MiniLM-L6-v2`.
- The same question is run through both searches so the rankings can be compared.
- Small checks confirm chunk length, overlap, empty text, and cleaned spacing.

## Example

The notebook asks: "Who can I claim as a dependent?"

Keyword search and vector search each print a top 5. Every line shows a rank, a similarity score from 0 to 1, and a citation such as `IRS Pub 501, page 12`. The last cell prints whether Publication 501 is in the vector top 5.

TODO: paste the top 5 from each search after you run Section 8. Do not fill this in from memory.

## What is not built yet (roadmap)

- A model that writes an answer from the retrieved pages, with citations.
- An evaluation set of tax questions, the expected publication and page, and a score for each search method.
- Moving the notebook code into `tax_rag.py`.

## How it works

```text
IRS PDFs
  -> pages
  -> chunks
  -> search (keyword or vector)
  -> top 5 results with citations
```

## Run it yourself

These steps are for a Mac. No API key and no paid service are required. The notebook downloads the PDFs. Run it from the `notebooks/` folder. The code looks for data one folder up.

```bash
git clone https://github.com/YOUR_USERNAME/tax-rag-agent-eval.git
cd tax-rag-agent-eval
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open `notebooks/01_tax_rag_basics.ipynb` in VS Code or Jupyter. Select the `.venv` kernel. Choose Run All. The first vector-search run downloads `all-MiniLM-L6-v2` once. Later runs reuse it.

## Project structure

```text
tax-rag-agent-eval/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    └── 01_tax_rag_basics.ipynb
```

Running the notebook creates `data/raw/` (the PDFs and `sources.csv`) and `data/processed/chunks.csv`. Those folders are not committed. `src/` and `tests/` are empty placeholders.

## Data source and disclaimer

The publications are public documents from irs.gov. This is a learning and portfolio project. It is not tax advice.

## About

[Your name] · [LinkedIn URL]

I built this to practice retrieval and evaluation for AI in tax.

I built this while refreshing my Python skills. I used an AI coding assistant as a tutor, and I wrote and ran each step myself so I could explain every part of it.
