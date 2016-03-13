## How to use _novelgraphs_

**Import module**

`import novelgraphs as ng`

**Initialize Text**

`tt = ng.Text('some text is here')`

**Import annotator**

`ann = ng.annotators.CoreNLP()`

**Activate annotator**

`ann.annotate(tt)`

**Table**

`tt.tags`