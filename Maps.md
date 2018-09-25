a map allows to map coordinates from R^m to R^n.

# ConstantMap
Assigns a constant value, independent of position.
```YAML
!ConstantMap
map:
  <dimension>: <double>
  <dimension>: <double>
...
```
__Domain:__ _inherited_  
__Codomain__: keys in map  
[example](https://github.com/SeisSol/easi/blob/master/examples/0_constant.yaml)

# IdentityMap
Does nothing in particular (same as !Any).
```YAML
!IdentityMap
```
__Domain:__ _inherited_  
__Codomain__: _domain_

# AffineMap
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
# PolynomialMap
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

# FunctionMap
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
# ASAGI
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

# SCECFile
Looks up fault parameters in SCEC stress file (as in http://scecdata.usc.edu/cvws/download/tpv16/TPV16_17_Description_v03.pdf).
```YAML
!SCECFile
file: <string>
```
__Domain:__ _inherited_, must be 2D  
__Codomain__: cohesion, d_c, forced_rupture_time, mu_d, mu_s, s_dip, s_normal, s_strike

_file:_ Path to a SCEC stress file  
[example](https://github.com/SeisSol/easi/blob/master/examples/f_16_scec.yaml#L8)  

# EvalModel
Provides values by evaluating another easi tree.
```YAML
!EvalModel
parameters: [<parameter>,<parameter>,...]
model: <component>
(...) here are calculated the parameters
components: <component>
(...) here are calculated the outputs of EvalModel as a function of the parameters calculated above
```
__Domain:__ _inherited_  
__Codomain__: keys of parameters  
[example](https://github.com/SeisSol/easi/blob/9e93f35fbacc950d00534643c59a64dff306a381/examples/120_initial_stress.yaml#L19): [b_xx, b_yy, b_zz, b_xy, b_yz, b_xz] are defined through the component "!STRESS_STR_DIP_SLIP_AM", which depends itself on several parameters (mu_d, mu_s, etc).
One of these parameter "strike" is set to vary spatially through an "!AffineMap". "!EvalModel" allows to evaluate this intermediate variable before executing the "!STRESS_STR_DIP_SLIP_AM" component.

# OptimalStress

This function allows computing the stress which would result in faulting in the rake direction on the optimally oriented plane defined by strike and dip angles (this can be only a virtual plane if such optimal orientation does not correspond to any segment of the fault system). The principal stress magnitudes are prescribed by the relative prestress ratio R (R=1/(1+S)), the effective confining stress (effectiveConfiningStress = tr(sii)/3) and the stress shape ratio s2ratio = (s2-s3)/(s1-s3), where s1>s2>S3 are the principal stress magnitudes, following the procedure described in Ulrich et al. (2018),methods section A6. To prescribe R, static and dynamic friction (mu_s and mu_d) as well as cohesion are required.


```YAML
    components: !OptimalStress
      constants:
        mu_d:      <double>
        mu_s:      <double>
        strike:    <double>
        dip:       <double>
        rake:      <double>
        cohesion:  <double>
        s2ratio:   <double>
```

__Domain:__ _inherited_  
__Codomain__: stress components (s_xx, s_yy, s_zz, s_xy, s_yz and s_xz)


# STRESS_STR_DIP_SLIP_AM (deprecated)

This routine is now replaced by the more complete and exact 'OptimalStress' routine.
It is nevertheless preserved in the code for being able to run the exact setup we use for the Sumatra SC paper (Upoff et al., 2017). It is mostly similar with the 'OptimalStress' routine, but instead of a rake parameter, the direction of slip can only be pure strike-slip and pure dip-slip faulting (depending on the parameter DipSlipFaulting). In this routine the  s_zz component of the stress tensor is prescribed (and not the confining stress tr(sii)/3) as in 'OptimalStress'.

```YAML
    components: !STRESS_STR_DIP_SLIP_AM
      constants:
        mu_d:      <double>
        mu_s:      <double>
        strike:    <double>
        dip:       <double>
        DipSlipFaulting: <double> (0 or 1)
        cohesion:  <double>
        s2ratio:   <double>
```

__Domain:__ _inherited_  
__Codomain__: stress components (s_xx, s_yy, s_zz, s_xy, s_yz and s_xz)

[example](https://github.com/SeisSol/easi/blob/9e93f35fbacc950d00534643c59a64dff306a381/examples/120_initial_stress.yaml#L44)

# SpecialMap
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
