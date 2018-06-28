There are a number of extension packages that are linked in via the Extensions package. Most of these run via  [```ProcessObject```](https://reference.wolfram.com/language/ref/ProcessObject.html)  instead of  [```LibraryLink```](https://reference.wolfram.com/language/LibraryLink/tutorial/Overview.html)  simply because it was easier to write.

<a id="psi4" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Psi4

```mathematica
<<ChemTools`Extensions`Psi4`
```

### Installation

Install Psi4 if necessary:

```mathematica
Psi4Build[]
```

    (*Out:*)
    
    "Built to ~/Library/Mathematica/ApplicationData/ChemTools/Extensions/psi4/bin. Took 0 min."

### Binary

There's a little wrapper for the Psi4 binary that actually calls Psi4

```mathematica
$Psi4
```

    (*Out:*)
    
![extensions-4965190811116340299](./img/extensions-4965190811116340299.png)

### Input File Configuration

The Psi4 input file generator is a little bit complex. It uses the function  ```Psi4ConfigureCall```  and a slew of options to set up an input file to be passed to Psi4. The way these options move from high- to low-level can be a bit involved.

The most bare-bones possible call provides a set of molecules (or single molecule) and a function to call.

```mathematica
Psi4ConfigureCall@
  <|
    "Molecules"->{{"O", {0, 0, 0}}},
    "Function"-><|"Call"->"energy", "Arguments"->{"scf"}|>
    |>
```

    (*Out:*)
    
![extensions-9217318042038393614](./img/extensions-9217318042038393614.png)

If it is useful this can be elaborated upon at a later date. For the most part this has been handled and there will be a pre-made function to set up a run for whatever property is of interest.

### Single-Point

We can then use the  ```$Psi4```  object to calculate things. Here's a way to run a single-point calculation on a molecule:

```mathematica
vcl = ImportString["vinyl chloride", "ChemObject"]; 
 vclels = vcl["ElementPositions"]; 
 out=$Psi4@Psi4Energy@vclels
```

    (*Out:*)
    
![extensions-4579958049304891109](./img/extensions-4579958049304891109.png)

We can then access portions of this output. Here's a way to get the main output file data:

```mathematica
Short@out["output.dat"]
```

    (*Out:*)
    
    {<<1>>,<|"ZMatrix"->None,"MolTable"->None,<<1>>,"Properties"->{"M"…"p"->,<<14>>,<<1>>},"MetaInfo"->{}|>}

And we extract the energy from this:

    (*Out:*)
    
    -536.8736736700377605`18.729872108265432

And an energy of  around  ```-540```  Hartrees doesn't seem ridiculous

### Scans

Configure a dihedral scan in Psi4:

```mathematica
vclcom = vcl["CenterOfMass"]; 
 scanels=
  Append[
    ChemTools`Formats`ChemFormatsConvert[Append[vclels, {"X", vclcom}], "ZMatrix"],
    {"Ar", Length[vclels]+1, 3.1077, 2, 180, 1, #}
    ]; 
 scan=
  Psi4EnergyScan[
    <|
      "Molecules"->scanels,
      "Scan"->{{0,180,60}},
      "Configuration"->{
        "BasisSet"->"cc-pvqz"
        }
      |>
    ]
```

    (*Out:*)
    
![extensions-2163233934856185810](./img/extensions-2163233934856185810.png)

Extract the input file string:

```mathematica
scan["input.dat"]//StringTrim
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"molecule mol {\n\tCl\n\tC 1 1.71174\n\tC 2 1.33244 1 2.15025\n\tH 3 2.13278 2 0.43492 1 3.14148\n\tH 4 2.48131 3 0.450246 2 3.1415\n\tH 5 1.85827 4 1.56907 3 0.0000242934\n\tX 6 2.13237 5 1.49914 4 0.000039543\n\tAr 7 3.1077 2 180 1 pyVar_1\n\t}\n\nset  { basis cc-pvqz }\nfor ( pyVar_1 in range(0, 180, 60) ):\n\t[ mol_1.pyVar_1 ] = [ pyVar_1 ]\n\tenergy('scf')"</code></pre>

### One-Electron Properties

The link provides access to the  [oeprop](http://www.psicode.org/psi4manual/master/oeprop.html)  module in Psi4. These are the properties that may be expressed in terms of the one-electron wavefunctions.

```mathematica
$Psi4@Psi4OneElectronProperty[vclels, "Properties"->{"OrbitalExtents"}]
```

    (*Out:*)
    
![extensions-4186336305385982324](./img/extensions-4186336305385982324.png)