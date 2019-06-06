Gestures are currently being redone so that they are no longer defined by the hardware being used but instead are defined by a set of definitions which then can use input from all supported hardware. 

To track the progress on this issue [go here](https://github.com/maine-imre/handwaver/issues/14)

---
# Table of Contents
## Table of Contents
### Table of Contents
## Table of Contents
* [Layers](https://github.com/maine-imre/handwaver/wiki/Gestures#layers)

---

## Layers
There are 3 layers to the gesture system.
* The base layer adds support for hardware by using their specific APIs to grab the input from the sources and feed it into the next layers by adding their inputs to the relevant parts of the Imre gestures struct
* The middle layer defines states of the body. For example: defining whether a finger is extended or not.
* The Top Layer uses the definitions from the middle layer to give functionality to the gestures when performed in certain contexts.

---



---
updated 6/6/2019