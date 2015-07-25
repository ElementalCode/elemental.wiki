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

This is the the Work Space Format. It's how Elemental will store the code while it's in development.

### Boilerplate stuff
[This](http://scratchblocks.github.io/#html%20%3A%3A%20hat%20events%0Ahead%20%3A%3A%20cstart%20control%0A%2F%2F%20stuff%0Abody%20%3A%3A%20celse%0A%2F%2F%20stuff%0A%3A%3Acend%20cap) becomes this:

```
{
  head: [
    // stuff
  ],
  body: [
    //stuff
  ]
}
```