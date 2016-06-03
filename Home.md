#Welcome to the novelgraphs wiki!

## How to use _novelgraphs_

**Path to module**

```python
import os
import sys
sys.path.insert(0, os.path.abspath('../novelgraphs/'))
```

**Import module**

```python
import novelgraphs as ng
```

**Initialize Text**

```python
tt = ng.Text('some text is here', tokenizer='corenlp', corenlp_path='path to CoreNLP library'))
```

_Parameters:_

`tokenizer=None` - No tokenization.

`tokenizer='corenlp'` - Stanford CoreNLP tokenization (by default).

`tokenizer='nltk'`- NLTK tokenization.

**Import annotator**

```python
ann = ng.annotators.CoreNLP()
```

**Activate annotator**

```python
ann.annotate(tt)
```

**Annotated Table**

```python
tt.tags
```

**Pipelining annotators**

```python
corenlp = ng.annotators.CoreNLP()
nernpid = ng.annotators.NerNpID()
quote = ng.annotators.Quote()
pipeline = ng.annotators.Pipeline([corenlp, nernpid, quote])
pipeline.annotate(tt)
```

**Extracting relations**

```python
import networkx as nx
sentences = ng.interaction.extractors.Sentences()
count = ng.interaction.aggregators.Count()
novelgraph = ng.NovelGraph(sentences, count)
graph = novelgraph(text)
nx.draw_networkx(graph)
```

## How to calculate characters in text

```python
character_occurencies = text.tags.groupby('NerNpID').CharacterID.first().value_counts()
character_occurencies.index = character_occurencies.index.map(lambda i: ' '.join(text.characters[i]))
```

## How to extract quoted speech from text

```python
text.tags.groupby('QuotationID').Token.apply(' '.join)
```