# Summary of available components

Maps: 
[ConstantMap](#constantmap), 
[IdentityMap](#identitymap), 
[AffineMap](#affinemap), 
[PolynomialMap](#polynomialmap), 
[FunctionMap](#functionmap), 
[ASAGI](#asagi), 
[SCECFile](#scecfile), 
[EvalModel](#evalmodel) and 
[SpecialMap](#specialmap)  
Filter:
[Any](#Any), 
[AxisAlignedCuboidalDomainFilter](#axisalignedcuboidaldomainfilter), 
[SphericalDomainFilter](#sphericaldomainfilter), 
[GroupFilter](#groupfilter) and 
[Switch](#switch)  
Builders:
[LayeredModel](#layeredmodel) and 
[Include](#include)

# Glossary
__Domain and codomain__: The set of all permitted inputs to a given function is called the domain of the function, while the set of permissible outputs is called the codomain.  
__Map__: a map is a function transforming an input into an output.  
__Filter__: A filter is a boolean function which either accepts or rejects points of the domain.  
__Composite components__: a single instance of such component can be manipulated in the same way as a group of them. Basically, it means that several components can be plugged to process a chain of operations. Maps and filters are both composites.


# easi components
In the following is a list of all components currently available in easi.

Every component has a domain m and a codomain n which can be thought of as a mapping *R<sup>m</sup>* &#8594; *R<sup>n</sup>*.
That is, a component accepts vectors in *R<sup>m</sup>* and passes vectors in *R<sup>n</sup>* to its child components (or as a result).  
The dimensions are labeled and a childs input dimensions must match its parent's output dimensions.

# Composite components
Each composite may have a sequence of child components. Composite itself is abstract and may not be instantiated.
```YAML
!ABSTRACT
components:
  - <Component>
  - <Component>
  - ...
```  
[example](https://github.com/SeisSol/easi/blob/master/examples/1_groups.yaml)  

Alternative for composites with a single child:
```YAML
!ABSTRACT
components: <Component>
```

Remark: Composites must of at least one child component.


## Map
Map allows to map coordinates from R^m to R^n.

### ConstantMap
Assigns a constant value, independent of position.
```YAML
!ConstantModel
map:
  <dimension>: <double>
  <dimension>: <double>
...
```
__Domain:__ _inherited_  
__Codomain__: keys in map  
[example](https://github.com/SeisSol/easi/blob/master/examples/0_constant.yaml)

### IdentityMap
Does nothing in particular (same as !Any).
```YAML
!IdentityMap
```
__Domain:__ _inherited_  
__Codomain__: _domain_

### AffineMap
Implements the affine mapping y=Ax+t.
```YAML
!AffineMap
matrix:
  <dimension>: [<double>, <double>, ...]
  <dimension>: [<double>, <double>, ...]
  ...
translation:
  <dimension>: <double>
  <dimension>: <double>
  ...
```
__Domain:__ _inherited_   
__Codomain__: keys of matrix / translation

By convention, the input dimensions are ordered lexicographically (according to the ASCII code, i.e. first 0-9, then A-Z, and then a-z), hence the first entry in a matrix row corresponds to the the first input dimension in  lexicographical order.

_Example:_ Say we have a row in matrix which reads "p1: [a,b,c]", and a corresponding row in translation "p1: d". Furthermore, assume rho, mu, and lambda are the input dimensions.
Then p1 = a * lambda + b * mu + c * rho + d.  
[example](https://github.com/SeisSol/easi/blob/master/examples/3_layered_linear.yaml)
### PolynomialMap
Assigns a value using a polynomial for every parameter.
```YAML
!PolynomialMap
map:
  #             x^n,      ...,        x,        1
  <dimension>: [<double>, ..., <double>, <double>]
  <dimension>: [<double>, ..., <double>, <double>]
  ...
```
__Domain:__ _inherited_ but may only be a one dimension  
__Codomain__: keys in map  
[example](https://github.com/SeisSol/easi/blob/master/examples/62_landers.yaml#L35)  

### FunctionMap
Implements a mapping described by an ImpalaJIT function.
```YAML
!FunctionMap
map:
  <dimension>: <function_body>
  <dimension>: |
    <long_function_body>
  ...
```
__Domain:__ _inherited_  
__Codomain__: keys in map

The <function_body> must an be ImpalaJIT function (without surrounding curly braces). The function gets passed all input dimensions automatically. 

_Example_: Input dimensions are x,y,z.
Then "p1: return x * y * z;" yields p1 = x * y * z. (Note: Don't forget the return statement.)  
[example](https://github.com/SeisSol/easi/blob/master/examples/5_function.yaml)  
_Known issues_: some c statements are not recognized by ImpalaJIT. In particular, the comment statements (// or /* */), the exponential notation (use pow(10.,3.) instead of 1e3), and the 'else if' test (use else { if () {}}).
### ASAGI
Looks up values using ASAGI (with trilinear interpolation).
```YAML
!ASAGI
file: <string>
parameters: [<parameter>,<parameter>,...]
var: <string>
```
__Domain:__ _inherited_  
__Codomain__: keys in parameters

_file:_ Path to a NetCDF file that is compatible with ASAGI  
_parameters:_ Parameters supplied by ASAGI in order of appearance in the NetCDF file
_var:_ The NetCDF variable which holds the data (default: data)  
[example](https://github.com/SeisSol/easi/blob/master/examples/101_asagi.yaml)

### SCECFile
Looks up fault parameters in SCEC stress file (as in http://scecdata.usc.edu/cvws/download/tpv16/TPV16_17_Description_v03.pdf).
```YAML
!SCECFile
file: <string>
```
__Domain:__ _inherited_, must be 2D  
__Codomain__: cohesion, d_c, forced_rupture_time, mu_d, mu_s, s_dip, s_normal, s_strike

_file:_ Path to a SCEC stress file  
[example](https://github.com/SeisSol/easi/blob/master/examples/f_16_scec.yaml#L8)  

### EvalModel
Provides values by evaluating another easi tree.
```YAML
!EvalModel
parameters: [<parameter>,<parameter>,...]
model: <component>
```
__Domain:__ _inherited_  
__Codomain__: keys of parameters  
[example](https://github.com/SeisSol/easi/blob/9e93f35fbacc950d00534643c59a64dff306a381/examples/120_initial_stress.yaml#L19)  

### SpecialMap
Evaluates application-defined special functions.
```YAML
!<registered-name>
constants:
  <parameter>: <double>
  <parameter>: <double>
  ...
```
__Domain:__ _inherited_ without constant parameters  
__Codomain__: user-defined

_Example:_
We want to create a function which takes three input parameters and supplies two output parameters:
```C++
#include "easi/util/MagicStruct.h"
struct Special {
struct in {
  double i1, i2, i3;
};
in i;

struct out {
  double o1, o2;
};
out o;

inline void evaluate() {
    o.o1 = exp(i.i1) + i.i2;
    o.o2 = i.i3 * o.o1;
}
};

SELF_AWARE_STRUCT(Special::in, i1, i2, i3)
SELF_AWARE_STRUCT(Special::out, o1, o2)
```
Register this file with the parser:
```C++
easi::YAMLParser parser(3);
parser.registerSpecial<Special>("!Special");
```
And use it in the following way, e.g.:
```YAML
!Special
constants:
  i2: 3.0
```
The domain of !Special is now i1, i3 and the codomain is o1, o2. i2 is constant the has the value 3.

## Filter
Filters accept only a subsets of points and allows for the spatial partitioning of models.

### Any
Any mostly serves as a root node and accepts every point and every group.
```YAML
!Any
```
__Domain:__ _inherited_  
__Codomain__: _domain_  
[example](https://github.com/SeisSol/easi/blob/3f5783097808c486962fe8fa253f7738db3cfacb/examples/1_groups.yaml#L1)  

### AxisAlignedCuboidalDomainFilter
Accepts only points inside an axis-aligned bounding box, i.e. when lx <= x <= ux and ly <= y <= uy and ...
```YAML
!AxisAlignedCuboidalDomainFilter
limits:
  <dimension>: [<double>, <double>] # [lx, ux]
  <dimension>: [<double>, <double>] # [ly, uy]
  ...
```
__Domain:__ _codomain_  
__Codomain__: keys of limits  
[example](https://github.com/SeisSol/easi/blob/master/examples/f_103_scec.yaml#L28)  

### SphericalDomainFilter
Accepts only points inside a sphere, i.e. when ||x-c|| <= r.
```YAML
!SphericalDomainFilter
radius: <double>
centre:
  <dimension>: <double>
  <dimension>: <double>
  ...
```
__Domain:__ _codomain_  
__Codomain__: keys of centre

### GroupFilter
Accepts only points belonging to a set of groups.
```YAML
!GroupFilter
groups: [<int>,<int>,...]
```
__Domain:__ _inherited_  
__Codomain__: _domain_  
[example](https://github.com/SeisSol/easi/blob/master/examples/120_sumatra.yaml#L7)  

### Switch
Can be used to use select a component based on the requested parameters.
```YAML
!Switch
[<parameter>,<parameter>,...]: <component>
[<parameter>,<parameter>,...]: <component>
...
```
__Domain:__ _inherited_  
__Codomain__: _domain_  
[example](https://github.com/SeisSol/easi/blob/master/examples/120_sumatra.yaml#L1)  

# Builders
Builders are not components by itself, but build a subtree using available components.

## LayeredModel
Defines parameters at nodes, which are interpolated inbetween nodes.
```YAML
!LayeredModel
map: <map> # Mapping to 1D (root component)
interpolation: (lower|upper|linear) 
parameters: [<dimension>, <dimension>, ...] # order of dimension
nodes:
  <double>: [<double>, <double>, ...] # key: node position, value: dimension values
  <double>: [<double>, <double>, ...]
  ...
```
__Domain:__ _inherited_ but may only be a one dimension  
__Codomain__: length of coefficients sequence

Interpolation methods:  
_lower_: Take the value of the lower (smaller) node  
_upper_: Take the value of the upper (larger) node  
_linear_: Linear interpolation  
[example](https://github.com/SeisSol/easi/blob/master/examples/3_layered_linear.yaml)

## Include
Includes another configuration file.
```YAML
!Include <filename>
```  
[example](https://github.com/SeisSol/easi/blob/master/examples/f_120_sumatra.yaml#L24)