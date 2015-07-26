_This article uses unformatted scratchblocks syntax to show how blocks will look._

This page will provide a unified syntax for Elemental, based on conversations being held in [the forums](https://scratch.mit.edu/discuss/topic/134554/). Go there or open an issue to voice your opinion on any potential changes here.
## Block Definitions
The blocks are sorted into 4 categories. The first 2, Elements and Attributes, deal with HTML. The other 2, Selectors and Properties, deal with CSS (styling the HTML).
###Elements Category
The Elements category contains a large number of nearly-identical blocks that represent HTML elements. An element block is the basic piece in the construction of any website in Elemental. It looks something like this:

`▾ div () + :: cstart`

Its parameters are as follows:
* `▾`: a chevron button, which is used to collapse or uncollapse the contents of the element
* `()`: an input into which users can drag a `([ v] = [])` block to set an attribute
* `+`: a button to expand the number of attribute inputs

The Element blocks have one of 2 shapes, depending on whether or not they can contain other elements: `cstart` and `stack`. Additionally, the special `html` block is a combination `cstart/hat` because it is the outermost element in a webpage and therefore cannot be stacked.

The following Element blocks have the `cstart` shape:
* `head`
* `body`
* `div`
* `span`
* etc...

The following Element blocks have the `stack` shape:
* `img`
* `input`

The Elements category also contains the `text []` block, which has a `stack` shape and can be used to insert text anywhere into any `cstart`-shaped element.

##Save Format

This is the the Work Space Format. It's how Elemental will store the code while it's in development. Basically, it's a renamed ZIP file that contains all of the HTML, JS, and CSS resources. Javascript libraries exist to create ZIP files without going to the server. The editor will read in the ZIP file and parse it to the block format.

JSON files exist to show the positions of scripts and other metadata about the project (like title and description)

    myproject.elemproj
    |-index.html
    |-styles.css
    |-funny_dog_picture.jpg
    |-scripts.js
    |-_elem_files
     |-index.html.json
     |-styles.css.json
     |-scripts.js.json