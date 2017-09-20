# Strategies

## Smalltalk DSL
The advantage of this method is that all work is done in a Smalltalk image, with all the normal advantages

## Template
The advantage is that you can use standard web dev tools (e.g. Dreamweaver). This is probably more important when you have a team where different members have coding vs. web design responsibilities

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