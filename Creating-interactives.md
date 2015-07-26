Interactives are a great resource for teaching and practicing concepts in the CSFG. The guidelines below aim to keep consistency among interactives. It also allows developers to make modifications to existing interactive with ease.

## Types of interactives

We have two types of interactives within the guide:

**External:** These are interactives that run on a webpage by themselves. These are usually run in a full screen mode, and are accessed by a link from the guide.

**Inpage:** These interactives run within the chapter text and are generally smaller examples. However, these interactives can be copied from outside the repository and still function by themselves.


## Interactive requirements

A completed interactive requires the following to be included in the master branch of the repository:
- The interactive is primarily written in JS, HTML, and CSS.
- Extra libraries/scripts that have been used have been used and attributed correctly.
- The main file of the interactive should have the same name as its folder (for example the deceiver interactive's main file is `deceiver.html`).
- An `README.md` file explaining the interactive, linking to any necessary wiki pages.
- A `languages.csv` file for text translations, provided by a language code (see [list of language codes](http://www.w3schools.com/tags/ref_language_codes.asp)).
- The interactive should be within a `<div>` with class `interactive` (see templates below).
- Be easily accessible on desktop and mobile, or show a disclaimer that it is suited for desktop use only.
- Abides by the repository contribution style guidelines.
- Uses Bootstrap for responsive design.

For external interactives:
- Accept a URL parameter `lang` for the current language (example `?lang=de`) that sets the interactive's language to the given value. If the translation for the interactive is not available, it defaults to English.
- Requires a thumbnail image showing the interactive in action. The file needs to be named as `thumbnail.png`, `thumbnail.jpg`, or `thumbnail.jpeg` (ordered by preference). The image should be at least 900px wide, and of moderate quality (small size is more important than quality).

For inpage interactives:
- Set the interactive's language using the HTML lang attribute (can be retrieved with JavaScript using `document.documentElement.lang`). If the translation for the interactive is not available, it defaults to English.

## Interactive template

We have provided a template folder for the creating new interactives called `base_files`, which can be found within the interactive folder.

    base_files/
    ├── index.html
    ├── img/
    ├── css/
    │   ├── foundation.min.css
    │   └── normalize.css
    └── js/
        ├── jquery.js
        ├── modernizr.js
        └── foundation.min.js


The `index.html` contains links to the necessary CSS & JS files, with some set useful default settings. Also the provided folder structure should be used for interactives. You will also need to change the `<title>` value for the page.

### Creating inpage interactive with template

To create an inpage interactive, copy the `base-files` folder and add your HTML within the start and end comments of the `index.html` file. When you create new CSS or JS files, these should be stored in the appropriate folders and included into your interactive within the start and end comments. Only HTML within the `<div class="interactive">` are copied, so only add HTML within the start and end comments.

### Creating external interactive with template

For external interactives you can change the template to suit (you can ignore the inpage start and end comments), however you should still abide by the guidelines above.