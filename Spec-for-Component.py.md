This is very much a work in progress.

### File structure

Currently component is a single python file, it is possible that in the future it will become a full module but apart from making the name slightly misleading this won't make it backward-incompatible.

### Consuming components in python

Not sure how things are going to work out yet, probably going to be either:

```python
from component import example_content
```

Which requires some magic to get it to import the right module (although I'm fairly confident that I know how to do this).

Downsides of this approach are:
* The library can't expose functions without namespacing them to prevent collisions.
* Import has to be a module, can't just be a function

```python
from component import require

example_component = require("example-component")
```
Upsides:
* Allows library to expose functions without namespacing them
* Allows requiring of a module or a function or simple a text string (by exporting that in the python file).  

Downsides:
* strays slightly from a pythony approach (feels like node)

Using the second method exports could work like:

```python
from component import export

@export
def my_function(){

}
```