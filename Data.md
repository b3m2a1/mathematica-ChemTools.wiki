<a id="data-lookup" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Data Lookup

The ChemTools data framework provides access to a bunch of different pieces of chemical data. The most general part of the framework is the function  ```ChemDataLookup``` , which simply attempts to retrieve the requested data.

```mathematica
<<ChemTools`Data` 
 Snippet[ChemDataLookup["water", "SDFFiles"], 10]
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"962\n  -OEChem-06261820153D\n\n  3  2  0     0  0  0  0  0  0999 V2000\n    0.0000    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0\n    0.2774    0.8929    0.2544 H   0  0  0  0  0  0  0  0  0  0  0  0\n    0.6068   -0.2383   -0.7169 H   0  0  0  0  0  0  0  0  0  0  0  0\n  1  2  1  0  0  0  0\n  1  3  1  0  0  0  0\nM  END"</code></pre>

Many different pieces of data can be accessed. The full list can be seen in the  ```$ChemDataSources``` .

```mathematica
$ChemDataSources//Keys//RandomSample[#, 15]&
```

    (*Out:*)
    
    {"BondDistances","PubChemComponentIDs","PubChemParentIDs","CharacterTables","PubChemNames","Electronegativity","CustomAtoms","UnitConversions","MolTable","SpaceGroups","AtomColors","SDFFiles","AtomicNumber","Symbol","2DStructures"}

For instance, while we can look up standard things like an element's  ```"AtomicNumber"``` , we can also access things like  ```"CharacterTables"``` :

```mathematica
ChemDataLookup["D3d", "CharacterTables"]
```

    (*Out:*)
    
![data-4008154790341451603](./img/data-4008154790341451603.png)

Or bond-distances (in Å) as averaged from the  [Pitt Quantum Repository](https://datarepository.wolframcloud.com/resources/PittQuantumRepository) :

```mathematica
ChemDataLookup["CCl", "BondDistances"]
```

    (*Out:*)
    
    1.773`

Lookups vectorize by default for efficiency reasons, so multi-argument lookups may be done with the wrapper  ```Query``` .

```mathematica
ChemDataLookup[
  {
    Query["C", "C", 1], Query["C", "C", 2], 
    Query["C", "C", 3], Query["C", "C", "Aromatic"]
    }, 
  "BondDistances"
  ]
```

    (*Out:*)
    
    {1.508`,1.492`,1.459`,1.486`}

Where efficient, results cache by default for speed, but we can clear the cache with  ```ChemDataCacheClear``` .

Each data source used by  ```ChemDataLookup```  is a  ```ChemData```  object:

```mathematica
RandomChoice@$ChemDataSources
```

    (*Out:*)
    
![data-106400858444626661](./img/data-106400858444626661.png)

Built-in sources (i.e. those in  ```$ChemDataSources``` ) can be edited in a mutable way:

```mathematica
ChemData["NISTMass"]["Fake"]=1000
```

This will then propagate through to  ```ChemDataLookup``` :

```mathematica
ChemDataLookup["Fake", "NISTMass"]
```

    (*Out:*)
    
    1000

This can be reset in a similar way:

```mathematica
ChemData["NISTMass"]["Fake"]=. 
 ChemDataLookup["Fake", "NISTMass"]
```

    (*Out:*)
    
    Missing["NoNISTMass","Fake"]

Many parts of the ChemTools package make use of this data, so much of the package behavior can be tuned by changing the data extracted from these sources.

<a id="pubchem-and-chemspider" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## PubChem and ChemSpider

Wrappers for PubChem and ChemSpider functionality are embedded in the data framework, and can be loaded via:

```mathematica
<<ChemTools`Data`PubChem
```

and

```mathematica
<<ChemTools`Data`ChemSpider
```

respectively.

Most of the interesting behavior has already been merged into the data sources.