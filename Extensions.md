There are a number of extension packages that are linked in via the Extensions package. Most of these run via  [```ProcessObject```](https://reference.wolfram.com/language/ref/ProcessObject.html)  instead of  [```LibraryLink```](https://reference.wolfram.com/language/LibraryLink/tutorial/Overview.html)  simply because it was easier to write.

<a id="psi4" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Psi4

One of the external interfaces provided is to the electronic structure package  [Psi4.](http://www.psicode.org/)  You can load the connection like this:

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

If the system has to build and compile Psi4 you'll see a little window that tracks your progress:

![extensions-8074168915089645092](./img/extensions-8074168915089645092.png)

There's a little wrapper for the Psi4 binary that actually calls Psi4

```mathematica
$Psi4
```

    (*Out:*)
    
![extensions-6525237292199848662](./img/extensions-6525237292199848662.png)

This is just an alias for 

```mathematica
Psi4@$Psi4Dir
```

    (*Out:*)
    
![extensions-5674023033375460179](./img/extensions-5674023033375460179.png)

and you can supply any directory that provides access to  ```bin/psi4```  if you want to use a different Psi4 installation.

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
    
![extensions-8299893354917803665](./img/extensions-8299893354917803665.png)

If it is useful this can be elaborated upon at a later date. For the most part this has been handled and there will be a pre-made function to set up a run for whatever property is of interest.

### Single-Point

We can then use the  ```$Psi4```  object to calculate things. Here's a way to run a single-point calculation on a molecule:

```mathematica
vcl = ImportString["vinyl chloride", "ChemObject"]; 
 vclels = vcl["ElementPositions"]; 
 out=$Psi4@Psi4Energy@vclels
```

    (*Out:*)
    
![extensions-2506556233552759940](./img/extensions-2506556233552759940.png)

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
    
![extensions-6636919198477752951](./img/extensions-6636919198477752951.png)

Extract the input file string:

```mathematica
scan["input.dat"]//StringTrim
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"molecule mol {\n\tCl\n\tC 1 1.71174\n\tC 2 1.33244 1 2.15025\n\tH 3 2.13278 2 0.43492 1 3.14148\n\tH 4 2.48131 3 0.450246 2 3.1415\n\tH 5 1.85827 4 1.56907 3 0.0000242934\n\tX 6 2.13237 5 1.49914 4 0.000039543\n\tAr 7 3.1077 2 180 1 pyVar_1\n\t}\n\nset  { basis cc-pvqz }\nfor ( pyVar_1 in range(0, 180, 60) ):\n\t[ mol_1.pyVar_1 ] = [ pyVar_1 ]\n\tenergy('scf')"</code></pre>

### One-Electron Properties

The link provides access to the  [oeprop](http://www.psicode.org/psi4manual/master/oeprop.html)  module in Psi4. These are the properties that may be expressed in terms of the one-electron wavefunctions.

```mathematica
out=$Psi4@Psi4OneElectronProperty[vclels, "Properties"->{"OrbitalExtents"}]; 
 StringCases[
  out["output.dat"], 
  which:DigitCharacter~~
    Whitespace~~LetterCharacter~~Whitespace~~DigitCharacter~~
  xyzr:Repeated[Whitespace~~NumberString, 4]:>
      Floor@Internal`StringToDouble[which]->
        AssociationThread[
          {"x", "y", "z", "r"},
          Map[Internal`StringToDouble, StringSplit[xyzr]]
          ]
  ]
```

    (*Out:*)
    
    {0-><|"x"->3.2466869184`,"y"->0.0621279459`,"z"->0.0037333295`,"r"->3.3125481939`|>,1-><|"x"->1.4312074702`,"y"->1.0532904221`,"z"->0.0325164356`,"r"->2.5170143279`|>,2-><|"x"->10.7134557718`,"y"->0.1915771908`,"z"->0.0325251933`,"r"->10.9375581558`|>,3-><|"x"->3.3110756455`,"y"->0.1350141301`,"z"->0.0771144181`,"r"->3.5232041937`|>,4-><|"x"->3.3607035999`,"y"->0.1124520668`,"z"->0.0408739769`,"r"->3.5140296436`|>,5-><|"x"->3.2836016075`,"y"->0.0991575718`,"z"->0.1223090113`,"r"->3.5050681906`|>,6-><|"x"->3.2963554217`,"y"->0.167966003`,"z"->0.0407649328`,"r"->3.5050863576`|>,7-><|"x"->3.0492260387`,"y"->1.1273477389`,"z"->0.8410559907`,"r"->5.0176297684`|>,8-><|"x"->7.9027010227`,"y"->1.2545937235`,"z"->0.7849140843`,"r"->9.9422088305`|>,9-><|"x"->7.8515070009`,"y"->3.8252578231`,"z"->0.7175615656`,"r"->12.3943263896`|>}

### Geometry Optimization

Access is provided to Psi4's geometry optimization routine:

```mathematica
out=$Psi4@Psi4GeometryOptimize[vclels];
```

```mathematica
out["output.dat"][[-1, "MolTable"]]
```

    (*Out:*)
    
    {{"CL",{-0.987081306337`,0.138979445838`,-0.000029527506`}},{"C",{0.681519309539`,-0.55620763637`,0.000042522046`}},{"C",{1.764611233764`,0.202327834608`,0.000048927722`}},{"H",{0.665652931482`,-1.623935176841`,-0.000056319987`}},{"H",{2.73460576847`,-0.258132041658`,-0.000055614194`}},{"H",{1.723184459835`,1.273435633956`,0.000047583524`}}}

### Wrappers

There are a number of high-level wrappers to Psi4 functionality provided, particularly via the object framework. Here's one use:

```mathematica
vcl["OrbitalsPlot"]["Orbitals"->{3}, "Mode"->"Cached"]
```

    (*Out:*)
    
![extensions-3211527802733239018](./img/extensions-3211527802733239018.png)

<a id="open-babel" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Open Babel

Along with the Psi4 connection there is a connection to  [OpenBabel](http://openbabel.org/wiki/Main_Page) , which delegates to the pybel Python module or the obabel CLI by defaut. You can load this like so:

```mathematica
<<ChemTools`Extensions`OpenBabel`
```

### Installation

If necessary, build and download OpenBabel

```mathematica
OBBuild[]
```

    (*Out:*)
    
    "Built to ~/Library/Mathematica/ApplicationData/ChemTools/Extensions/openbabel. Took 0.0000237 min."

As with psi4, when you build OpenBabel you'll see a little terminal window that tracks your progress:

![extensions-1041802019547540920](./img/extensions-1041802019547540920.png)

As with the  ```Psi4```  object there's a custom  ```OpenBabel```  object

```mathematica
$OpenBabel
```

    (*Out:*)
    
![extensions-5921833897785079946](./img/extensions-5921833897785079946.png)

You can pass a custom one of these to the basic function  ```OBRun```  function to use a different  ```OpenBabel```  installation.

### Basic Run

The core runners are the functions  ```OBRun```  and  ```OBPyRun``` , where  ```OBPyRun```  simply layers on top of  ```OBRun``` . The interface to  ```OBRun```  is still a work in progress, so suggestions and clarifications are welcome.

 Here's a way to convert a file from one format to another via the  [obabel](https://openbabel.org/docs/dev/Command-line_tools/babel.html)  CLI:

```mathematica
infile=
  First@
    URLDownload[
      "https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/cid/146261/record/SDF/?record_type=3d&response_type=save&response_basename=Structure3D_CID_146261",
      FileNameJoin@{$TemporaryDirectory, "mox.sdf"}
      ];
```

```mathematica
OBRun[infile, "OutputFile" -> "mox.pdb"]
```

    (*Out:*)
    
    "1 molecule converted"

```mathematica
FileNameJoin@{$TemporaryDirectory, "mox.pdb"}//ReadString//Snippet[#, 5]&
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"COMPND    146261 \nAUTHOR    GENERATED BY OPEN BABEL 2.4.1\nHETATM    1  O   UNL     1       0.774  -0.756  -0.110  1.00  0.00           O  \nHETATM    2  C   UNL     1      -0.212   0.063   0.503  1.00  0.00           C  \nHETATM    3  C   UNL     1       0.973   0.663  -0.164  1.00  0.00           C  "</code></pre>

Or get some basic properties via  [obprop](https://openbabel.org/wiki/Obprop) :

```mathematica
OBRun[infile, "Mode"->"obprop"]~Snippet~5
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"name             146261\nformula          C3H6O\nmol_weight       58.0791\nexact_mass       58.0419\ncanonical_SMILES C[C@@H]1CO1\t146261"</code></pre>

Or the molecule energy (from the MMFF94 force field) via  [obenergy](https://openbabel.org/wiki/Obenergy) :

```mathematica
OBRun[infile, "Mode"->"obenergy"]~Snippet~-8
```

<pre class="program"><code style="width: 100%; white-space: pre-wrap;">-----------Out-----------
"     TOTAL ANGLE BENDING ENERGY =  0.45338 kcal/mol\n     TOTAL STRETCH BENDING ENERGY =  0.00995 kcal/mol\n     TOTAL TORSIONAL ENERGY =  2.91510 kcal/mol\n     TOTAL OUT-OF-PLANE BENDING ENERGY =  0.00000 kcal/mol\n     TOTAL VAN DER WAALS ENERGY =  1.03092 kcal/mol\n     TOTAL ELECTROSTATIC ENERGY =  3.24469 kcal/mol\n\nTOTAL ENERGY =  8.02257 kcal/mol"</code></pre>

### Python

More serious calculations can be done via the  ```OBPyRun```  interface. It uses the  [PyTools](https://github.com/b3m2a1/mathematica-PyTools)  package to run things through the  [pybel](https://openbabel.org/docs/dev/UseTheLibrary/Python_Pybel.html)  interface.

```mathematica
mox=ImportString["methyl-oxirane", {"ChemicalStructure", "ElementPositions"}];
```

Here's an example of calculating the energy of methyl-oxirane off the UFF force-field:

```mathematica
OBPyRun[
  mox,
  ff = openbabel.OBForceField.FindForceField[String@"UFF"];
  ff.Setup[pybelMol.OBMol];
  ff.Energy[]//Print
  ]
```

    (*Out:*)
    
    1.31114137871`*^30

This is also one of the small number of routines cooked into the connection:

    (*Out:*)
    
    1.31114137871`*^30

### Sessions

In general  ```OBPyRun```  delegates to  ```RunProcess``` , but it's also possible to use a  ```"Session"```  to speed things up. To do so we simply pass  ```"Session"->True```  to any of the methods. If we do this a python runtime is kept alive in the background.

Here's an example:

```mathematica
OBPyRun[
  mox,
  ff = openbabel.OBForceField.FindForceField[String@"UFF"];
  ff.Setup[pybelMol.OBMol];
  ff.Energy[]//Print
  ]//RepeatedTiming
```

    (*Out:*)
    
    {0.1337207777777777717`2.,1.31114137871`*^30}

```mathematica
OBPyRun[
  mox,
  ff = openbabel.OBForceField.FindForceField[String@"UFF"];
  ff.Setup[pybelMol.OBMol];
  ff.Energy[]//Print,
  "Session"->True
  ]//RepeatedTiming
```

    (*Out:*)
    
    {0.0264066315789473621`2.,1.31114137871`*^30}

And here's the runtime:

```mathematica
Processes[][[1]]
```

    (*Out:*)
    
![extensions-927674737499527246](./img/extensions-927674737499527246.png)

The session will keep track of any definitions we have made, e.g.:

```mathematica
OBPyRun[
  mox,
  ff = openbabel.OBForceField.FindForceField[String@"UFF"];,
  "Session"->True
  ]
```

Then if we check this definition later:

```mathematica
OBPyRun[
  mox,
  ff//Print,
  "Session"->True
  ]
```

    (*Out:*)
    
    "<openbabel.OBForceField; proxy of <Swig Object of type 'OpenBabel::OBForceField *' at 0x1075f5c00> >"

We can also pass the key  ```"Restart"```  to restart the session.

```mathematica
OBPyRun[
  mox,
  ff//Print,
  "Session"->"Restart"
  ]
```

OpenBabel::runerr: "Error in OpenBabel run:\n\n\!\(\*RowBox[{\"\\\"Traceback (most recent call last):\\\\n  File \\\\\\\"<stdin>\\\\\\\", line 2, in <module>\\\\n  File \\\\\\\"<string>\\\\\\\", line 27, in <module>\\\\nNameError: name 'ff' is not defined\\\"\"}]\)"

And if we pass the key  ```"Close"```  it will remove the session:

```mathematica
OBPyRun[
  mox,
  ff//Print,
  "Session"->"Close"
  ]
```

```mathematica
Processes[]
```

    (*Out:*)
    
    {}