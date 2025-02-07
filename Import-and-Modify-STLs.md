# Fusion 360

## Insert STL
* Mesh > Insert Mesh > Select .stl from computer.

## Change Surface to Solid
* Repair holes in mesh to make it solid.

## Change the Surface Count (adjust low/high poly)
* Mesh > Modify > Reduce
    * "Proportion" is a scale factor, so set to a value less than 1 to make it low poly.
    * There does seem to be a limit on how low you can go. No difference between .5 and .025 noticed.

## Convert Mesh to Solid
* Mesh > Modify > Convert Mesh
    * Parametric, Faceted.
    * This can hang for a bit as it computes.
        * The more facets, the longer the time.
    * Better to low poly the object before doing this to reduce time and complexity.

## Split Object
Split the object into pieces and keep only the desired part.

1. Create an offset plane at the level to make a cut.
2. Solid > Modify > Split Body
    * Select the body, and then the offset plane.

## Scale Object
* Solid > Modify > Scale