# NLP Lab

My Natural Language Processing lab work, done as Jupyter notebooks in Python. Each one covers a classic NLP technique, implemented by hand first and then compared with what libraries like NLTK and scikit-learn give you.

## Notebooks

| Notebook | Topics |
|---|---|
| `NLP Lab-1` | Text preprocessing basics |
| `Assignment_2 1622.ipynb` | WordNet: synsets, definitions, hypernym hierarchies, path similarity between word pairs, homonyms in context |
| `LAB3 copy.ipynb` | Brown corpus n-gram statistics (unigram/bigram/trigram), a bigram language model with add-one smoothing on Gutenberg text, ambiguity and coreference examples |
| `NLP LAB 5.ipynb` | Term frequency, IDF and TF-IDF computed manually, then checked against `TfidfVectorizer`, and cosine similarity between documents |

## Running

```bash
pip install nltk pandas numpy scikit-learn jupyter
jupyter notebook
```

Each notebook downloads the NLTK corpora it needs on first run.
