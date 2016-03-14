## How to use _novelgraphs_

**Import module**

`import novelgraphs as ng`

**Initialize Text**

`tt = ng.Text('some text is here', tokenizer='', corenlp_path='path to file'))`

**Parameters:** 

`tokenizer=None` - No tokenization.

`tokenizer=CoreNLP` - Stanford CoreNLP tokenization (by default).

`tokenizer=NLTK`- NLTK tokenization.

**Import annotator**

`ann = ng.annotators.CoreNLP()`

**Activate annotator**

`ann.annotate(tt)`

**Table**

`tt.tags`