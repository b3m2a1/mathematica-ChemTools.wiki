ChemTools supports a few little graphics aides in the  ```Graphics``` context for two and three dimensional molecule viewing, as well as some specialized functions for other cases. Here's a quick look at what can be done.

First load the package:

```mathematica
<<ChemTools`Graphics`
```

This provides two functions  ```ChemGraphics``` and  ```ChemGraphics3D``` . Both operate on a molecule table structure, e.g. as imported here:

```mathematica
water=ImportString["water", {"ChemEntity", "AtomsBonds"}]
```

    (*Out:*)
    
    {{"O",{0.`,0.`,0.`}},{"H",{0.2774`,0.8929`,0.2544`}},{"H",{0.6068`,-0.2383`,-0.7169`}},{1,2,1},{1,3,1}}

The 2D representation simply projects down onto the xy-plane:

```mathematica
ChemGraphics[water]
```

    (*Out:*)
    
![graphics-3421912010603940794](./img/graphics-3421912010603940794.png)

We can pick a different axis system for this:

```mathematica
ChemGraphics[water, "AxisAlign"->{{1,0,0}->{0, 1, 0}, {0,0,1}->{1, 0, 0}}]
```

    (*Out:*)
    
![graphics-1789244374270775191](./img/graphics-1789244374270775191.png)

This can also be done with the inertial axes, which can help project into the plane:

```mathematica
ChemGraphics[water, "AxisAlign"->{"C"->{0,0,1}, "A"->{1, 0, 0}}]
```

    (*Out:*)
    
![graphics-8745427974478374537](./img/graphics-8745427974478374537.png)

We can check that this is indeed doing what we asked:

```mathematica
ChemGraphics[water, 
  "AxisAlign"->{"C"->{0,0,1}, "A"->{1, 0, 0}},
  "InertialAxes"->True, Axes->True
  ]
```

    (*Out:*)
    
![graphics-8583895990023221006](./img/graphics-8583895990023221006.png)

We can do the same in 3D:

```mathematica
ChemGraphics3D[water, 
  "AxisAlign"->{"C"->{0,0,1}, "A"->{1, 0, 0}},
  "InertialAxes"->True, Axes->True
  ]
```

    (*Out:*)
    
![graphics-6132118103514869671](./img/graphics-6132118103514869671.png)

Support also exists for various styling options, allowing us to make a classic tube-style display:

```mathematica
ChemGraphics3D[water, "AtomicRadius"->.05]
```

    (*Out:*)
    
![graphics-5565373967051965910](./img/graphics-5565373967051965910.png)

Support for a  ```"MoleculeTheme"``` setting like  ```PlotTheme``` is set to happen at some point.