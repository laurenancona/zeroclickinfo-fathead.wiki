# Fields for Fatheads

[DDG Documentation](https://docs.duckduckhack.com/resources/fathead-overview.html#output-fields)

_* = required_

DDG Name | CRAN Name | CRAN Markup | Desc |
----------|----------|--------|-----------|
Full article title*  | - | `<body> > <h2>`|This must be unique across the data set of this Instant Answer.  |
Type of entry* |  | _static value_: A | `A` for articles, `D` for disambiguation pages (displays a list of articles), or `R` for redirects () |
For redirects only | | | An alias for a title such as a common variation. The format is the full title of the Redirect.|
Leave this field empty | | | |
Categories | | | An article can have multiple categories, and category pages will be created automatically. | 
Leave this field empty | | | |
Related topics | | | One or more article titles, that are related to the article. This will be turned into a list of links displayed beside the answer. |
Leave this field empty | | | |
External links | | |These will be displayed first when an article is shown. The canonical example is an official site, which looks like `[$url Official site]\n`.  |


