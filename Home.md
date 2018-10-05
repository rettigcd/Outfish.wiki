Welcome to the Outfish wiki!

# Features

* Select html nodes using CSS selector syntax.
* Fluent String parsing.
* Reports offending strings for parseInt, parseDouble, etc
* parses JavaScript data into DOM
* JSON parsing
* Built in Regex matching
* scraper(ScrapeRequest) => HtmlDocument

# Notes

## Attribute selectors are slow.

Currently attribute parsing is slow and not performed unless it is needed.  
Adding a node-name to the selector will allow the search algorythm to only parse the attributes on matching nodes.
	
var x = node.Find(".myClass"); // slow because it has to parse attributes on every single node so it can check class.
var y = node.Find("a.myClass"); // faster since it only needs to parse that attributes on the <a> nodes.
	
## Selecting by #id is not Order(1).

	This feature would require a lot of additional complexity and I haven't found it to be that beneficial.
	If you need it to be Order(1), you can grab the value and reference it yourself.
	
