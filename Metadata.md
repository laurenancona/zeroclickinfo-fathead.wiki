# Fields for Fatheads

[DDG Documentation](https://docs.duckduckhack.com/resources/fathead-overview.html#output-fields)

_* = required_

DDG Name | CRAN Name | CRAN Markup | Desc |
----------|----------|--------|-----------|
Full article title*  | - | `<body> > <h2>`|This must be unique across the data set of this Instant Answer.  |
Type of entry* |  | _static value_: A | `A` for articles, `D` for disambiguation pages (displays a list of articles), or `R` for redirects () |
For redirects only | | | An alias for a title such as a common variation. The format is the full title of the Redirect.|
_Leave empty_ | | | |
Categories | | | An article can have multiple categories, and category pages will be created automatically. | 
_Leave empty_ | | | |
Related topics | | | One or more article titles, that are related to the article. This will be turned into a list of links displayed beside the answer. |
_Leave this field empty_ | | | |
External links | | |These will be displayed first when an article is shown. The canonical example is an official site, which looks like `[$url Official site]\n`.  |
_For disambiguation pages only_ | | | |
Image | | | You can reference one external image that we will download and reformat for display. |
Abstract | | `<body> > <p>` |  |
URL | | `<samp>http://linktopackage.com</samp>` | This is the full URL for the source. Ideally the URL should be specific to the article so more information about the result is easily accessible. Relative URLs will have the `source_domain` from the metadata prepended to them.
