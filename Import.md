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
    
    {{{{3,2},{"O",{0.`,0.`,0.`}},{"H",{0.2774`,0.8929`,0.2544`}},{"H",{0.6068`,-0.2383`,-0.7169`}},{1,2,1},{1,3,1}},{"ID"->"962","IDTag"->"-OEChem-06301802163D"}}}

By default it returns a list of molecule specifications and properties. If we want to just get the atoms and bonds (as they're generally the most useful) we can do this with a different property accessor:

```mathematica
ImportString[waterSDF, {"MOLTable", "AtomsBonds"}]
```

    (*Out:*)
    
    {{"O",{0.`,0.`,0.`}},{"H",{0.2774`,0.8929`,0.2544`}},{"H",{0.6068`,-0.2383`,-0.7169`}},{1,2,1},{1,3,1}}

We can also get a  ```Graphics```  or  ```Graphics3D```  for the molecule: 

```mathematica
ImportString[waterSDF, {"MOLTable", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
![import-4747881148413204105](./img/import-4747881148413204105.png)

Note that this compares favorably to the built-in importer:

```mathematica
ImportString[waterSDF, {"MOLTable", "AtomsBonds"}]//RepeatedTiming//First
```

    (*Out:*)
    
    0.0022554863636363638`2.

```mathematica
ImportString[waterSDF, 
  {"MOL", {"EdgeRules", "EdgeTypes", "VertexCoordinates", "VertexTypes"}}]//RepeatedTiming
```

    (*Out:*)
    
    {0.0035166028368794327`2.,{{1->2,1->3},{"Single","Single"},{{0.`,0.`,0.`},{27.74`,89.29`,25.44`},{60.68`,-23.830000000000002`,-71.69`}},{"O","H","H"}}}

### Entity-like Imports

This type of import is effectively a subcase of the MOL-type import, but it automatically goes off and finds the structure:

```mathematica
ImportString["vinyl chloride", {"ChemEntity", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
![import-1174374411430458323](./img/import-1174374411430458323.png)

Any valid  ```"Chemical"``` -type  ```Entity```  string will work, too

```mathematica
ImportString["CarbonDioxide", {"ChemEntity", "Graphics3D"}, ImageSize->Small]
```

    (*Out:*)
    
![import-1292261307852413697](./img/import-1292261307852413697.png)

### ZMatrix Imports

Support for  [Gaussian ZMatrix](http://gaussian.com/zmat/)  import is also provided. Here's a sample:

```mathematica
zmat =
 "C
 C 1 0.58
 C 2 1. 1 0.96
 C 3 0.58 2 0.96 1 3.14
 C 4 1.53 3 1.18 2 -0.52
 C 5 0.58 4 1.18 3 -3.14
 C 6 1.41 5 0.62 4 0.52
 C 7 1.73 6 0.62 5 3.14
 C 8 1.41 7 0.62 6 3.14
 C 9 0.58 8 0.62 7 3.14
 C 10 1.53 9 1.18 8 -0.52
 C 11 0.58 10 1.18 9 -3.14
 C 12 1. 11 0.96 10 0.52
 C 13 0.58 12 0.96 11 3.14
 
 1 4 1
 1 6 1
 1 7 1
 2 3 1
 2 5 1
 2 8 1
 3 7 1
 3 10 1
 4 8 1
 4 9 1
 5 7 1
 5 12 1
 6 8 1
 6 11 1
 7 9 1
 7 11 1
 7 13 1
 8 10 1
 8 12 1
 8 14 1
 9 14 1
 10 13 1
 11 14 1
 12 13 1"
```

Now we can import this as a  ```Graphics3D``` , with smaller atomic radii:

```mathematica
ImportString[zmat, {"ZMatrix", "Graphics3D"}, "AtomicRadius"->.05]
```

    (*Out:*)
    
![import-2581583437393115671](./img/import-2581583437393115671.png)

### OpenBabel Formats

If you have the OpenBabel connection set up you can use it as a format converter via the  ```"ChemFormat"```  import mode. Here's an example of that, first we start with some data in the  [C3D1](http://open-babel.readthedocs.io/en/latest/FileFormats/Chem3D_Cartesian_1_format.html)  file format:

```mathematica
c3d1String =
  "14
  C   1      -0.7071   -0.4082   -0.2887     1     4     6     7
  C   2      -0.7071   -0.4082    0.2887     1     3     5     8
  C   3      -0.7071    0.4082   -0.2887     1     2     7    10
  C   4      -0.7071    0.4082    0.2887     1     1     8     9
  C   5       0.0000   -0.8165   -0.2887     1     2     7    12
  C   6       0.0000   -0.8165    0.2887     1     1     8    11
  C   7       0.0000    0.0000   -0.8660     1     1     3     5     9    11    13
  C   8       0.0000    0.0000    0.8660     1     2     4     6    10    12    14
  C   9       0.0000    0.8165   -0.2887     1     4     7    14
  C   10      0.0000    0.8165    0.2887     1     3     8    13
  C   11      0.7071   -0.4082   -0.2887     1     6     7    14
  C   12      0.7071   -0.4082    0.2887     1     5     8    13
  C   13      0.7071    0.4082   -0.2887     1     7    10    12
  C   14      0.7071    0.4082    0.2887     1     8     9    11";
```

And OpenBabel imports this just fine, despite the fact that Mathematica doesn't support this somewhat obscure format.

```mathematica
ImportString[c3d1String, {"ChemFormat", "Graphics3D"}, "Format"->"C3D1", "AtomicRadius"->.05]
```

    (*Out:*)
    
![import-8740549713980402947](./img/import-8740549713980402947.png)