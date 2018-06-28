A fully-featured discrete variable representation package is built into ChemTools. It provides a large base of built-in DVR utilities and also may be extended at will.

The heart of the package is the  ```ChemDVRObject``` :

```mathematica
<<ChemTools`DVR` 
 dvr = ChemDVRObject["Cartesian1DDVR"]
```

    (*Out:*)
    
![dvr-3904151871043946777](./img/dvr-3904151871043946777.png)

As with large portions of the package it is implemented in an object-oriented way to allow for more flexible use and better encapsulation.

<a id="basic-dvr" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## Basic DVR

Test DVR functionality is built in directly. Calling a DVR object without any arguments will calculate and plot the DVR wavefunctions. We can supply arguments to select how these display and how many:

```mathematica
dvr[
  "PlotDisplayMode"->Show, 
  "WavefunctionSelection"->5,
  "WavefunctionShifting"->"Energy",
  "WavefunctionScaling"->.5,
  "WavefunctionClipping"->None
  ]
```

    (*Out:*)
    
![dvr-8369702441338047581](./img/dvr-8369702441338047581.png)

If we want to set arguments that apply every time we call the DVR we can pass them via the  ```"RuntimeOptions"``` :

```mathematica
dvr["RuntimeOptions"]=
  {
    "PlotDisplayMode"->Show, 
    "WavefunctionSelection"->5,
    "WavefunctionShifting"->"Energy",
    "WavefunctionScaling"->.5,
    "WavefunctionClipping"->None
    };
```

Now when we call our DVR again it will use these automatically;

```mathematica
dvr[]
```

    (*Out:*)
    
![dvr-795583022599405158](./img/dvr-795583022599405158.png)

### Potentials

We can also use an arbitrary potential. There are a number of special potentials we can use, too:

```mathematica
dvr["PotentialFunction"->{"MultiWellPolynomial", "TurningPoints"->{-5, 0, 5}}]
```

    (*Out:*)
    
![dvr-2843937171153480684](./img/dvr-2843937171153480684.png)

Or we can supply a function directly:

<pre >
<code>
dvr["PotentialFunction"->(10(1-E<sup>-1/15*#</sup>)^2&), PlotRange->{0, 5}]
</code>
</pre>

    (*Out:*)
    
![dvr-4074255523434672647](./img/dvr-4074255523434672647.png)

### Masses

We can also play with the mass of our system:

<pre >
<code>
dvr["PotentialFunction"->(10(1-E<sup>-1/15*#</sup>)^2&), PlotRange->{0, 5}, "Mass"->.25]
</code>
</pre>

    (*Out:*)
    
![dvr-4586967124960494851](./img/dvr-4586967124960494851.png)

### Probability Density

Plot the probability density instead of the wavefunction:

<pre >
<code>
dvr[
  "PotentialFunction"->(10(1-E<sup>-1/15*#</sup>)^2&), 
  PlotRange->{0, 5}, "Mass"->.25,
  "PlotProbabilityDensity"->True
  ]
</code>
</pre>

    (*Out:*)
    
![dvr-3741032298068959063](./img/dvr-3741032298068959063.png)

### Range

Use a larger grid range

<pre >
<code>
dvr[
  "Range"->{-20, 20},
  "PotentialFunction"->(10(1-E<sup>-1/15*#</sup>)^2&), 
  PlotRange->{0, 5}, 
  "Mass"->.25,
  "PlotProbabilityDensity"->True
  ]
</code>
</pre>

    (*Out:*)
    
![dvr-4299460644312072876](./img/dvr-4299460644312072876.png)

### Points

Use fewer points on the grid

<pre >
<code>
dvr[
  "Range"->{-20, 20},
  "Points"->25,
  "PotentialFunction"->(10(1-E<sup>-1/15*#</sup>)^2&),
  PlotRange->{0, 5}, 
  "Mass"->.25,
  "PlotProbabilityDensity"->True
  ]
</code>
</pre>

    (*Out:*)
    
![dvr-1512047220194205403](./img/dvr-1512047220194205403.png)

One thing worth noting is that the object will store any passed values for the  ```"Points"```  and the  ```"Range"``` .

<a id="dvr-properties" style="width:0;height:0;margin:0;padding:0;">&zwnj;</a>

## DVR Properties

There are many parameters and things that may be requested of these objects, which we can see via:

```mathematica
dvr["Properties"]
```

    (*Out:*)
    
    {"Name","Range","Points","Defaults","File","Class","UUID","Grid","KineticEnergy","PotentialEnergy","GridPotentialEnergy","Wavefunctions","View","GridWavefunctions","InterpolatingWavefunctions","ExpectationValues","OperatorMatrix","FormatGrid"}

### Range, Points, and Grid

We can increase/decrease the number of points in our discretization or the domain we discretize upon:

```mathematica
MatrixPlot[dvr["Hamiltonian"]]
```

### Hamiltonian

We can access the Hamiltonian directly:

```mathematica
MatrixPlot[dvr["Hamiltonian"]]
```

    (*Out:*)
    
![dvr-7263548070700961953](./img/dvr-7263548070700961953.png)

### GridPotentialEnergy

Or see the potential energy plotted on the DVR grid:

```mathematica
ListLinePlot[dvr["GridPotentialEnergy"]]
```

    (*Out:*)
    
![dvr-3626467297131689715](./img/dvr-3626467297131689715.png)

### Energies

We can access just the energies

```mathematica
dvr["Energies"]
```

    (*Out:*)
    
    {0.4999999999997726`,1.4999999999997726`,2.500000000000682`,3.4999999999995453`,4.499999999999545`,5.5000000000009095`,6.499999999999773`,7.499999999999773`,8.500000000000114`,9.500000000000114`}

(Note the harmonic oscillator energy pattern—a comforting result as the default for this 1D DVR is a harmonic oscillator potential)

These will track directly with ℏ

```mathematica
dvr["Energies", "HBar"->2]
```

    (*Out:*)
    
    {0.9999999999882903`,3.0000000000070486`,4.999999999983288`,6.999999999993406`,9.000000000003524`,11.00000000000125`,13.000000000020918`,14.999999999980673`,17.000000000005002`,19.00000000000989`}

### Expectation Values

We can supply arbitrary functions for which to calculate the expectation value. These functions should take the grid or a gridpoint as the first argument. If the value can be computed listably it will.

The second argument is optional and will be the value of the wavefunction on the grid. Here's a way to calculate the expectation value of the coordinate:

```mathematica
dvr["ExpectationValues", #&, "WavefunctionSelection"->10]//Chop
```

    (*Out:*)
    
    {0,0,0,0,0,0,0,0,0,0}

### Operator Matrix Calculations

We can also compute matrix elements for an arbitrary operator (i.e. the elements of the matrix for which the expectation values are the diagonal elements). Here's a way to calculate the operator matrix for the coordinate, which is in turn just the overlaps between the wavefunctions:

```mathematica
MatrixPlot[dvr["OperatorMatrix", #&, "WavefunctionSelection"->10]//Chop]
```

    (*Out:*)
    
![dvr-3889900728127672864](./img/dvr-3889900728127672864.png)