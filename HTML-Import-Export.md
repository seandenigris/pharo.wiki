# Generation DSL

`ZnHtmlOutputStream` comes standard with Pharo:
```smalltalk
ZnHtmlOutputStream streamContents: [ :s |
	s tag: 'body' attributes: {'width'. '10'} do: [
		s tag: 'div' attributes: {'style'. 'padding:0px'} with: 'my text' ] ]
```

# Import

There are several libraries, including:
- Soup, which is good for HTML that you don't control because it deals gracefully with malformed markup

# Pipeline Idea
Can we write simple glue code (e.g. a visitor) to generate ZnHtmlOutputStream DSL from an HTML model (e.g. Soup)?