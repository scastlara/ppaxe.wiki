Documentation of ppaxe.core classes.

# Table of Contents

* [PMQuery](#PMQuery)  
* [Article](#Article) 
* [Sentence](#Sentence)
* [Protein](#Protein)
* [InteractionCandidate](#InteractionCandidate)
* [ReportSummary](#ReportSummary)
* [ProteinSummary](#ProteinSummary)
* [GraphSummary](#GraphSummary)


<a name="PMQuery"/>

# PMQuery

#### `annotate()`

Annotates the genes/proteins in the sentence using StanfordCoreNLP
trained NER tagger. Will add a list of tokens to the attribute "tokens".

#### `as_html()`

Writes tokenized sentences as HTML

#### `compute_features()`

Computes all the necessary features to predict if this InteractionCandidate
is a real interaction. Fills attribute features_sparse, which is a Scipy sparse matrix.

#### `count_genes()`

Returns how many times each gene appears.
Dictionary of gene objects with counts as values

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `disambiguate()`

Method for disambiguating the gene (convert it to the approved symbol if possible).

#### `extract_sentences(mode="split", source="fulltext")`

Finds sentence boundaries and saves them as sentence objects in the
attribute "sentences" as a list of Sentence objects.

- **`mode`** `str` `optional` `default = "split"`

   Split the sentences ("split") or use the whole "source" as a single sentence ("no-split").
Useful for developing and debugging.

- **`source`** `str` `optional` `default = "fulltext"`

   Use the "fulltext" or the "abstract" to extract sentences.

#### `features_todense()`

Returns features as a plain python list. Used for testing.

#### `get_articles()`

Retrieves the Fulltext or the abstracts of the specified Articles

#### `get_candidates()`

Gets interaction candidates candidates for sentence (attribute: candidates)
and all the proteins (attribute: proteins).

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `make_wordcloud()`

Creates a wordcloud image

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `predict()`

Computes the votes (prediction) of the candidate by using the Random Forest
 classifier trained with scikitlearn.

#### `predict_interactions(source="fulltext")`

Simple wrapper method to avoid calls to multiple methods.

- **`source`** `str` `optional` `default = "fulltext"`

   Retrieve the interactions in the article from the source (fulltext or abstract).

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `to_html()`

Transforms candidate to html with only involved proteins tagged and only
verbs between proteins tagged.

#### `to_html()`

Sentence to HTML string tagging the proteins and the verbs using <span> tags.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="Article"/>

# Article

#### `annotate()`

Annotates the genes/proteins in the sentence using StanfordCoreNLP
trained NER tagger. Will add a list of tokens to the attribute "tokens".

#### `as_html()`

Writes tokenized sentences as HTML

#### `compute_features()`

Computes all the necessary features to predict if this InteractionCandidate
is a real interaction. Fills attribute features_sparse, which is a Scipy sparse matrix.

#### `count_genes()`

Returns how many times each gene appears.
Dictionary of gene objects with counts as values

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `disambiguate()`

Method for disambiguating the gene (convert it to the approved symbol if possible).

#### `extract_sentences(mode="split", source="fulltext")`

Finds sentence boundaries and saves them as sentence objects in the
attribute "sentences" as a list of Sentence objects.

- **`mode`** `str` `optional` `default = "split"`

   Split the sentences ("split") or use the whole "source" as a single sentence ("no-split").
Useful for developing and debugging.

- **`source`** `str` `optional` `default = "fulltext"`

   Use the "fulltext" or the "abstract" to extract sentences.

#### `features_todense()`

Returns features as a plain python list. Used for testing.

#### `get_candidates()`

Gets interaction candidates candidates for sentence (attribute: candidates)
and all the proteins (attribute: proteins).

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `make_wordcloud()`

Creates a wordcloud image

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `predict()`

Computes the votes (prediction) of the candidate by using the Random Forest
 classifier trained with scikitlearn.

#### `predict_interactions(source="fulltext")`

Simple wrapper method to avoid calls to multiple methods.

- **`source`** `str` `optional` `default = "fulltext"`

   Retrieve the interactions in the article from the source (fulltext or abstract).

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `to_html()`

Transforms candidate to html with only involved proteins tagged and only
verbs between proteins tagged.

#### `to_html()`

Sentence to HTML string tagging the proteins and the verbs using <span> tags.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="Sentence"/>

# Sentence

#### `annotate()`

Annotates the genes/proteins in the sentence using StanfordCoreNLP
trained NER tagger. Will add a list of tokens to the attribute "tokens".

#### `compute_features()`

Computes all the necessary features to predict if this InteractionCandidate
is a real interaction. Fills attribute features_sparse, which is a Scipy sparse matrix.

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `features_todense()`

Returns features as a plain python list. Used for testing.

#### `get_candidates()`

Gets interaction candidates candidates for sentence (attribute: candidates)
and all the proteins (attribute: proteins).

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `predict()`

Computes the votes (prediction) of the candidate by using the Random Forest
 classifier trained with scikitlearn.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `to_html()`

Transforms candidate to html with only involved proteins tagged and only
verbs between proteins tagged.

#### `to_html()`

Sentence to HTML string tagging the proteins and the verbs using <span> tags.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="Protein"/>

# Protein

#### `annotate()`

Annotates the genes/proteins in the sentence using StanfordCoreNLP
trained NER tagger. Will add a list of tokens to the attribute "tokens".

#### `compute_features()`

Computes all the necessary features to predict if this InteractionCandidate
is a real interaction. Fills attribute features_sparse, which is a Scipy sparse matrix.

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `disambiguate()`

Method for disambiguating the gene (convert it to the approved symbol if possible).

#### `features_todense()`

Returns features as a plain python list. Used for testing.

#### `get_candidates()`

Gets interaction candidates candidates for sentence (attribute: candidates)
and all the proteins (attribute: proteins).

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `predict()`

Computes the votes (prediction) of the candidate by using the Random Forest
 classifier trained with scikitlearn.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `to_html()`

Transforms candidate to html with only involved proteins tagged and only
verbs between proteins tagged.

#### `to_html()`

Sentence to HTML string tagging the proteins and the verbs using <span> tags.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="InteractionCandidate"/>
# InteractionCandidate

#### `compute_features()`

Computes all the necessary features to predict if this InteractionCandidate
is a real interaction. Fills attribute features_sparse, which is a Scipy sparse matrix.

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `features_todense()`

Returns features as a plain python list. Used for testing.

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `predict()`

Computes the votes (prediction) of the candidate by using the Random Forest
 classifier trained with scikitlearn.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `to_html()`

Transforms candidate to html with only involved proteins tagged and only
verbs between proteins tagged.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="ReportSummary"/>

# ReportSummary

#### `create_pdf(outfile)`

Creates a pdf out of a markdown file.

- **`outfile`** `str` `required` `no default`

   Output filename of the pdf report. Will append ".pdf" to it.

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `make_report(outfile="report")`

Makes all the necessary steps to make the report.

- **`outfile`** `str` `optional` `default = "report"`

   Filename of the output file. Will append ".html" or ".pdf".

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `write_html(outfile)`

Writes a markdown with the report to outfile.

- **`outfile`** `str` `required` `no default`

   Output filename of the html report. Will append ".html" to it.


<a name="ProteinSummary"/>

# ProteinSummary

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `makesummary()`

Makes the summary of the proteins found using the NER

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_html(sorted_by="totalcount", reverse=True)`

Returns an html string with the desired count table by converting
the markdown table to html.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence

#### `table_to_md(sorted_by="totalcount", reverse=True)`

Returns a string with the table in Markdown with proteins sorted by
sorted_by.

- **`sorted_by`** `str` `optional` `default = "totalcount"`

   Sort table by total number of ocurrences of protein in sentences (sorted_by="totalcount"),
by total number of ocurrences in interactions (sorted_by="int_count"), by ocurrences in
left hand side of interaction (sorted_by="left") or righ hand side (sorted_by="right").

- **`reverse`** `bool` `optional` `default = True`

   Sort proteins in reverse order (from bigger to smaller) according to the sorted_by rule if True.
Reverse (smaller to bigger) if False.


<a name="GraphSummary"/>

# GraphSummary

#### `graph_to_json()`

Returns a json string with the graph prepared for cytoscape

#### `makesummary()`

Makes the summary of the interactions retrieved.

#### `table_to_html()`

Returns a string in html with the interactions sorted by votes/confidence

#### `table_to_md()`

Returns a string in markdown with the interactions sorted by votes/confidence
