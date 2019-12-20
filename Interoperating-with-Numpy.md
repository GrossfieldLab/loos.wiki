Many scientific programming tools, including scikitlearn and scipy, use NumPy arrays as their fundamental data types. For this reason, pyLOOS provides simple functions to get coordinates in and out of NumPy objects:

```
import loos
import numpy

molecule = loos.createSystem("filename")
vec = molecule.getCoords()
```
vec will be a NumPy array of floats, and vec.shape will be (numatoms, 3)

If we wish to translate the molecule, we could do something like
```
translation = numpy.array([1.0, 0.0, 0.0])
vec += translation
molecule.setCoords(vec)
```
Note: this could more easily be accomplished using native loos: `molecule.translate(loos.GCoord(1., 0., 0.))`
