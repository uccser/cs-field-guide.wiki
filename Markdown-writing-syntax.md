This article describes the syntax required for writing Markdown files within the CSFG project. The files use [Markdown](http://daringfireball.net/projects/markdown/) for basic elements, however we have implemented our own syntax for some extra CSFG specific features (which are converted to HTML with our own parser).

## Table of Contents

- [Headers](#headers)
- [Emphasis](#emphasis)
- [Lists](#lists)
- [Links](#links)
  - [Internal links](#internal-links)
    - [Chapter links](#chapters)
    - [Chapter subsection links](#chapter-subsections)
    - [Appendix links](#appendices)
  - [External links](#external-links)
  - [Glossary links](#glossary-links)
  - [Image links](#image-links)
- [Code](#code)
- [Tables](#tables)
- [Blockquotes](#blockquotes)
- [Horizontal Rule](#horizontal-rule)
- [Line Breaks](#line-breaks)
- [Math](#math)
- [Videos](#videos)
- [Images](#images)
- [Interactives](#interactives)
- [Files](#files)
- [Markdown syntax to avoid](#markdown-syntax-to-avoid)
- [Philosophy for syntax](#philosophy-for-syntax)


## Writing syntax

### Headers

Create headings using `#` before the heading text, the number of `#` states the level. 

```no-highlight
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

# H1
## H2
### H3
#### H4
##### H5
###### H6

---

The CSFG parser will automatic make each header a [permalink](http://en.wikipedia.org/wiki/Permalink) (mouseover a heading above for the link). Headers within chapters and appendices are also numbered.

### Emphasis

```no-highlight
Emphasis, aka italics, with *asterisks*.

Strong emphasis, aka bold, with **asterisks**.

Strikethrough uses two tildes. ~~Scratch this.~~
```

Emphasis, aka italics, with *asterisks*.

Strong emphasis, aka bold, with **asterisks**.

Strikethrough uses two tildes. ~~Scratch this.~~

---

### Lists

Lists can be created by starting each line with a `-` for unordered lists or `1.` for ordered lists. The list needs to be followed by a blank line, however it doesn't require one above it (we added this feature into our parser as we believe it makes the list easier to read as it's connected to the previous paragraph.

```
- Item 1
- Item 2
- Item 3

1. Item 1
2. Item 2
3. Item 3
```

- Item 1
- Item 2
- Item 3

1. Item 1
2. Item 2
3. Item 3

---

Nested lists can be created by indenting each level by 2 spaces.

```
1. Item 1
  1. A corollary to the above item, indented by 2 spaces.
  2. Yet another point to consider.
2. Item 2
  * A corollary that does not need to be ordered.
    * This is indented four spaces, because it's two for each level.
    * You might want to consider making a new list by now.
3. Item 3
```

1. Item 1
  1. A corollary to the above item, indented by 2 spaces.
  2. Yet another point to consider.
2. Item 2
  * A corollary that does not need to be ordered.
    * This is indented four spaces, because it's two for each level.
    * You might want to consider making a new list by now.
3. Item 3

---

### Links

There are several links that may be used:

- Internal links
  - Chapter links
  - Chapter subsection links
  - Appendix links
- External links
- Glossary links
- Image links

The general syntax for links is `[link text](link url)` where `link text` is the text to be displayed in the document, and `link url` is the destination of the link.

#### Internal links

These are links to pages within the Computer Science Field Guide. These links will not work when viewed in the Github Markdown renderer, however will function properly when run through the guide generator. For inter

##### Chapters

You can refer to a chapter page by writing the chapter name with `.html` at the end. The chapter name is converted to lowercase, with spaces replaced with dashes, and punctuation removed. See the examples below:

```no-highlight
Check out the [Algorithms chapter](algorithms.html).
Check out the [Network Communication Protocols chapter](network-communication-protocols.html).
```

*Note these links will not work on Github*

Check out the [Algorithms chapter](algorithms.html).

Check out the [Network Communication Protocols chapter](network-communication-protocols.html).

---

##### Chapter Subsections

You can refer to a subsection on a chapter page by following the same chapter syntax and then adding the subsection name at the end with a `#` separator, see examples below. All headers are subsections that have a link that can be linked to (called an anchor link). The subsection name is converted to lowercase, with spaces replaced with dashes, and punctuation removed.

```no-highlight
Check out the [searching section](algorithms.html#searching) in the Algorithms chapter.
```

*Note this link will not work on Github*

Check out the [searching section](algorithms.html#searching) in the Algorithms chapter.

---

##### Appendices

The full link must given for appendices (due to the large range):

```no-highlight
Check out the [Assessment Overview](/appendices/assessment-guides/new-zealand/assessment-guide-level-1-introduction.html).
```

*Note this link will not work on Github*

Check out the [Assessment Overview](/appendices/assessment-guides/new-zealand/assessment-guide-level-1-introduction.html).

---

#### External links

These are links to websites that are not a part of the Computer Science Field Guide. The URL should include the `http://` or `https://` as required.

```no-highlight
Check out [Google's website](https://www.google.com).
```

Check out [Google's website](https://www.google.com).

---

#### Glossary links

You can refer to a glossary term by linking to `glossary.html` and then including the glossary entry after a `#`. The glossary term is converted to lowercase, with spaces replaced with dashes, and punctuation removed. Note the link text and the glossary term do not need to match. See the example below:

```no-highlight
Find out more about [HyperText documents](glossary.html#hypertext) in the glossary.
```

*Note this link will not work on Github*

Find out more about [HyperText documents](glossary.html#hypertext) in the glossary.

---

#### Image links

You can link an image to a specific URL using the basic link syntax with the image syntax within the square brackets. See the example below:

```no-highlight
Enjoy this amusing XKCD comic on Python.

[{image xkcd-python.png}](http://xkcd.com/353/)
```

Enjoy this amusing XKCD comic on Python.

![XKCD Python Comic](http://imgs.xkcd.com/comics/python.png)

---


### Code

Code blocks are part of the Markdown spec, but syntax highlighting isn't. 

```no-highlight
Inline `code` has `back-ticks around` it.
```

Inline `code` has `back-ticks around` it.

Blocks of code are fenced by lines with three back-ticks <code>```</code>.

---

<pre lang="no-highlight"><code>```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
</code></pre>

---

### Tables

```no-highlight
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```

---

Colons can be used to align columns.

| Tables        | Are           | Cool |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

---

### Blockquotes

```no-highlight
> Blockquotes are very handy to emulate reply or output text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 
```

---

> Blockquotes are very handy to emulate reply or output text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 

---

### Horizontal Rule

Create a horizontal rule with three hyphens

```
---
```

---

### Line Breaks

My basic recommendation for learning how line breaks work is to experiment and discover -- hit &lt;Enter&gt; once (i.e., insert one newline), then hit it twice (i.e., insert two newlines), see what happens. You'll soon learn to get what you want. "Markdown Toggle" is your friend. 

Here are some things to try out:

```
Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.
```

---

Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also begins a separate paragraph, but...  
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.

---

### Math

**Note this only renders in our output (not on GitHub editor)**

To include math (either inline or as a block) use the following syntax. Math equations are rendered in MathJax using the LaTeX syntax. You can preview equations on [this website](http://www.tuhh.de/MathJax/test/sample-dynamic.html). A `{math}` block must be used when within a paragraph, and `{math-block}` must have a blank line before and after the equation, otherwise rendering errors occur.

```
This is inline math showing {math}2 + 3{math end}.

This is a math block:

{math-block}
\begin{bmatrix} 
s & 0 \\  
0 & s \\  
\end{bmatrix}
{math-block end}
```

---

### Videos

*Requires documentation*

### Images

The following text can be used to include images into the project:

```
{image face.png}
{image face.png wrap="left_wrap"}
{image face.png wrap="right_wrap" alt="This shows a face"}
```

The text follows the following syntax:

1. The word `image`.
2. The image's file name, stored in the images folder.
3. Optional - The `wrap` parameter for the image.
4. Optional - The `alt` parameter for description text of the image.

A set of images can be included and displayed side by side using the following syntax:

```
{image-set}
{image example-1.png}
{image example-2.png}
{image example-3.png alt="This is a description"}
{image-set end}
```

The wrap parameter is ignored in an `image-set`.

### Interactives

The following text can include an interactive into the project:

```
{interactive-inpage network-simulation}
{interactive-external network-simulation}
{interactive-external searching-boxes title="Searching Boxes - Part 1" parameters="max=2"}
{interactive-iframe parameters="max=2"}
```

The text follows the following syntax:

1. `interactive-inpage` for interactives to display in the page or `interactive-external` for a link to run the interactive in a new window.
2. The interactive's folder name, listed in the interactives folder.
3. Optional - The `title` parameter for the text to a external interactive.
4. Optional - The `parameters` parameter will be passed through the link to a external interactive.
5. Optional - The `thumbnail` parameter for an alternative thumbnail for the external interactive link. When not provided, it defaults to the `thumbnail.png` image within the interactive's folder. The alternative thumbnail must be stored in the interactive folder.

The `iframe` version requires the interactive to contain:

1. `data-iframe-height` attribute on the largest element in the interactive (most likely the `row` tag from the interactive template).
2. `<script src="../base-files/js/iframeResizer.contentWindow.min.js"></script>` at the end of the `body` element.

### Files

#### Link to file

This is a link to a [test file](files/test-file.pdf).

```
This is a link to a [test file](files/test-file.pdf).
```

#### Link download button

Use the following line to create a download button for the given file.

```
{file test-file.pdf}
{file test-file.pdf text="Python Test File"}
```

Optional - The `text` parameter for the text on the download button.

## Markdown syntax to avoid

The following is valid Markdown syntax that will correctly render, however we wish to avoid the follow:

- Using asterisks or pluses for unordered lists, we use minuses for consistency.
- Using inline HTML, we using our own include methods to add interactives, images, videos, etc.

## Philosophy for syntax

*Requires explanation from Jack*