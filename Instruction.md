## How to use _novelgraphs_

**Path to module**

`import os, sys`

`sys.path.insert(0, os.path.abspath('../novelgraphs/'))`

**Import module**

`import novelgraphs as ng`

**Initialize Text**

`tt = ng.Text('some text is here', tokenizer='corenlp', corenlp_path='path to CoreNLP library'))`

_Parameters:_

`tokenizer=None` - No tokenization.

`tokenizer='corenlp'` - Stanford CoreNLP tokenization (by default).

`tokenizer='nltk'`- NLTK tokenization.

**Import annotator**

`ann = ng.annotators.CoreNLP()`

**Activate annotator**

`ann.annotate(tt)`

**Annotated Table**

`tt.tags`