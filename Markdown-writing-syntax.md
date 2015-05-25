This article describes the syntax required for writing Markdown files within the CSFG project. The files use [Markdown](http://daringfireball.net/projects/markdown/) for basic elements, however we have implemented our own syntax for some extra CSFG specific features (which are converted to HTML with our own parser).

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

---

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

---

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

---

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

---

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

```no-highlight
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a relative reference to a repository file](../blob/master/LICENSE.md)
```

---

[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a relative reference to a repository file](../blob/master/LICENSE.md)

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

To include math (either inline or as a block) use the following syntax. Math equations are rendered in MathJax using the LaTeX syntax. You can preview equations on [this website](http://www.tuhh.de/MathJax/test/sample-dynamic.html). A `{math}` block must be used when within a paragraph, and `{math_block}` must have a blank line before and after the equation, otherwise rendering errors occur.

```
This is inline math showing {math}2 + 3{math end}.

This is a math block:

{math_block}
\begin{bmatrix} 
s & 0 \\  
0 & s \\  
\end{bmatrix}
{math_block end}
```

---

### Videos

*Requires documentation*

### Images

*Requires documentation*

### Interactives

*Requires documentation*

### Links to files/glossary

*Requires documentation*

## Markdown syntax to avoid

The following is valid Markdown syntax that will correctly render, however we wish to avoid the follow:

- Using asterisks or pluses for unordered lists, we use minuses for consistency.
- Using inline HTML, we using our own include methods to add interactives, images, videos, etc.

## Philosophy for syntax

*Requires explanation from Jack*
