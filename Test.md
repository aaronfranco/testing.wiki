#Marklight Syntax

##Headings

Add spaces to the start of a line.

     h1
      h2
       h3

##Emphasis

Use asterisks: *italic text* and **bold text**

##Line Breaks & Paragraphs

A line break creates a `<br>`.  
Consecutive line breaks create `<p>...</p>`.

##Links

Inline links have the link text in square brackets followed by the url (and optional title in quotes) in parentheses:  
[link text](http://marklighteditor.com/"optional title")

Reference links have their urls defined in the scratch pad (in the sidebar):  
[link text][1]

##Lists

Create unordered lists with a dash at the start of a line:

- Unordered
- List

Create ordered lists with a number followed by a period at the start of a line:

1. Ordered
2. List

##Quotes

Create blockquotes with a `>` at the start of a line:

>A quote.

##Code

Write inline code with backticks: `<code>...</code>`

Write blocks of code with two backticks at the start of a line:

    <pre>...</pre>

`<`, `>`, and `&` are automatically escaped.

##Lines

Three dashes:

---

[1]: http://marklighteditor.com/ "optional title"