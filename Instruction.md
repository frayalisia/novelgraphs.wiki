## How to use _novelgraphs_

**Import module**

`import novelgraphs as ng`

**Initialize Text**

`tt = ng.Text('some text is here', tokenizer='', corenlp_path='path to file'))`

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