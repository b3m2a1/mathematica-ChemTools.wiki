ChemTools provides ways to natively import a few different formats and a link to Psi4 to import many, many more. It provides these links directly via  ```Import```  and  ```ImportString``` , so there's no need to load the  ```ChemTools`Import` ```  package (although there is nothing wrong with doing that).

All we need to do is load ChemTools:

```mathematica
<<ChemTools`
```

And now we can use the importers

### MOL-type formats

The first file-types supported are the MOL-like files, these include XYZ, MOL, and SDF. First we'll download some data to import:

```mathematica
waterSDF=Snippet[ChemTools`Data`ChemDataLookup["Water", "SDFFiles"], 10]
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
962
  -OEChem-06301802163D

  3  2  0     0  0  0  0  0  0999 V2000
    0.0000    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    0.2774    0.8929    0.2544 H   0  0  0  0  0  0  0  0  0  0  0  0
    0.6068   -0.2383   -0.7169 H   0  0  0  0  0  0  0  0  0  0  0  0
  1  2  1  0  0  0  0
  1  3  1  0  0  0  0
M  END</code></pre>

Then we'll import this:

```mathematica
ImportString[waterSDF, "MOLTable"]
```

    (*Out:*)
    
    {{{{3, 2}, {"O", {0., 0., 0.}}, {"H", {0.2774, 0.8929, 
         0.2544}}, {"H", {0.6068, -0.2383, -0.7169}}, {1, 2, 1}, {1, 3, 
        1}}, {"ID" -> "962", "IDTag" -> "-OEChem-06301802163D"}}}

By default it returns a list of molecule specifications and properties. If we want to just get the atoms and bonds (as they're generally the most useful) we can do this with a different property accessor:

```mathematica
ImportString[waterSDF, {"MOLTable", "AtomsBonds"}]
```

    (*Out:*)
    
    {{"O", {0., 0., 0.}}, {"H", {0.2774, 0.8929, 
       0.2544}}, {"H", {0.6068, -0.2383, -0.7169}}, {1, 2, 1}, {1, 3, 1}}

We can also get a  ```Graphics```  or  ```Graphics3D```  for the molecule: 

```mathematica
ImportString[waterSDF, {"MOLTable", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
    
    RawBoxes["![import-4747881148413204105](./img/import-4747881148413204105.png)"]

Note that this compares favorably to the built-in importer:

```mathematica
ImportString[waterSDF, {"MOLTable", "AtomsBonds"}]//RepeatedTiming//First
```

    (*Out:*)
    
    0.0023

```mathematica
ImportString[waterSDF, 
  {"MOL", {"EdgeRules", "EdgeTypes", "VertexCoordinates", "VertexTypes"}}]//RepeatedTiming
```

    (*Out:*)
    
    {0.0035, {{1 -> 2, 1 -> 3}, {"Single", 
       "Single"}, {{0., 0., 0.}, {27.74, 89.29, 
        25.44}, {60.68, -23.83, -71.69}}, {"O", "H", "H"}}}

### Entity-like Imports

This type of import is effectively a subcase of the MOL-type import, but it automatically goes off and finds the structure:

```mathematica
ImportString["vinyl chloride", {"ChemEntity", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
    
    RawBoxes["![import-1174374411430458323](./img/import-1174374411430458323.png)"]

Any valid  ```"Chemical"``` -type  ```Entity```  string will work, too

```mathematica
ImportString["CarbonDioxide", {"ChemEntity", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
    
    RawBoxes["![import-1292261307852413697](./img/import-1292261307852413697.png)"]

### ZMatrix Imports

Support for  [Gaussian ZMatrix](http://gaussian.com/zmat/)  import is also provided. Here's a sample:

```mathematica
zmat=
"C\nC\t1\t0.58\nC\t2\t1.\t1\t0.96\nC\t3\t0.58\t2\t0.96\t1\t3.14\nC\t4\t1.53\t3\t1.18\t2\t-0.52\nC\t5\t0.58\t4\t1.18\t3\t-3.14\nC\t6\t1.41\t5\t0.62\t4\t0.52\nC\t7\t1.73\t6\t0.62\t5\t3.14\nC\t8\t1.41\t7\t0.62\t6\t3.14\nC\t9\t0.58\t8\t0.62\t7\t3.14\nC\t10\t1.53\t9\t1.18\t8\t-0.52\nC\t11\t0.58\t10\t1.18\t9\t-3.14\nC\t12\t1.\t11\t0.96\t10\t0.52\nC\t13\t0.58\t12\t0.96\t11\t3.14\n\n1\t4\t1\n1\t6\t1\n1\t7\t1\n2\t3\t1\n2\t5\t1\n2\t8\t1\n3\t7\t1\n3\t10\t1\n4\t8\t1\n4\t9\t1\n5\t7\t1\n5\t12\t1\n6\t8\t1\n6\t11\t1\n7\t9\t1\n7\t11\t1\n7\t13\t1\n8\t10\t1\n8\t12\t1\n8\t14\t1\n9\t14\t1\n10\t13\t1\n11\t14\t1\n12\t13\t1"
```

Now we can import this as a  ```Graphics3D``` , with smaller atomic radii:

```mathematica
ImportString[zmat, {"ZMatrix", "Graphics3D"}, "AtomicRadius"->.05]
```

    (*Out:*)
    
    
    RawBoxes["![import-2581583437393115671](./img/import-2581583437393115671.png)"]

### OpenBabel Formats

If you have the OpenBabel connection set up you can use it as a format converter via the  ```"ChemFormat"```  import mode. Here's an example of that, first we start with some data in the  [C3D1](http://open-babel.readthedocs.io/en/latest/FileFormats/Chem3D_Cartesian_1_format.html)  file format:

```mathematica
c3d1String=
"14\nC   1      -0.7071   -0.4082   -0.2887     1     4     6     7\nC   2      -0.7071   -0.4082    0.2887     1     3     5     8\nC   3      -0.7071    0.4082   -0.2887     1     2     7    10\nC   4      -0.7071    0.4082    0.2887     1     1     8     9\nC   5       0.0000   -0.8165   -0.2887     1     2     7    12\nC   6       0.0000   -0.8165    0.2887     1     1     8    11\nC   7       0.0000    0.0000   -0.8660     1     1     3     5     9    11    13\nC   8       0.0000    0.0000    0.8660     1     2     4     6    10    12    14\nC   9       0.0000    0.8165   -0.2887     1     4     7    14\nC   10      0.0000    0.8165    0.2887     1     3     8    13\nC   11      0.7071   -0.4082   -0.2887     1     6     7    14\nC   12      0.7071   -0.4082    0.2887     1     5     8    13\nC   13      0.7071    0.4082   -0.2887     1     7    10    12\nC   14      0.7071    0.4082    0.2887     1     8     9    11";
```

And OpenBabel imports this just fine, despite the fact that Mathematica doesn't support this somewhat obscure format.

```mathematica
ImportString[c3d1String, {"ChemFormat", "Graphics3D"}, "Format"->"C3D1", "AtomicRadius"->.05]
```

    (*Out:*)
    
    
    RawBoxes["![import-8740549713980402947](./img/import-8740549713980402947.png)"]