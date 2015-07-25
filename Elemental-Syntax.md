_This article uses unformatted scratchblocks syntax to show how blocks will look._

This page will provide a unified syntax for Elemental, based on conversations being held in [the forums](https://scratch.mit.edu/discuss/topic/134554/). Go there or open an issue to voice your opinion on any potential changes here.
## Block Definitions

###Element
An element block is the basic piece in the construction of any website in Elemental. It represents an HTML element. It looks something like this:

`[html v] () + :: cstart`

Its parameters are as follows:
* `[ v]`: a combo box (combination text input/dropdown) that allows the user to select the element's tagname. In the blocks palate, it is preset to `html`.
* `()`: an input into which users can drag a `([ v] = [])` block to set an attribute
* `+`: a button to expand the number of attribute inputs 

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