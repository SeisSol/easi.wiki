# easi components
In the following is a list of all components currently available in easi.
Note that components inherit all parameters from their parent components, if not stated otherwise.

Every component has a domain m and a codomain n which can be thought of as a mapping R^m -> R^n.
That is, a component accepts vectors in R^m and passes vectors in R^n to its child components (or as a result).  
If the domain is _inherited_, the parent determines the domain. If the codomain is _domain_, then its equal
to the dimension of the domain.

# Composite components
Each composite may have a sequence of child components. Composite itself is abstract and may not be instantiated.
```YAML
!ABSTRACT
components:
  - <Component>
  - <Component>
  - ...
```
Alternative for composites with a single child:
```YAML
!ABSTRACT
components: <Component>
```

Remark: Composites must of at least one child component.

## Filter
Filters accept only a subsets of points and allows for the spatial partitioning of models.

### Any
Any mostly serves as a root node and accepts every point and every group.
```YAML
!Any
```
__Domain:__ _inherited_  
__Codomain__: _domain_

### AxisAlignedCuboidalDomainFilter
Accepts only points inside an axis-aligned bounding box, i.e. when l1 <= x1 <= u1$ and l2 <= x2 <= u2$ and ...
```YAML
!AxisAlignedCuboidalDomainFilter
limits:
  x1: [<double>, <double>] # [l1, u1]
  x2: [<double>, <double>] # [l2, u2]
  ...
```
__Domain:__ number of keys in limits (x1,...,xn)  
__Codomain__: _domain_

### SphericalDomainFilter
Accepts only points inside a sphere, i.e. when ||x-c|| <= r.
```YAML
!SphericalDomainFilter
radius: <double>
centre: [<double>, <double>, ...]
```
__Domain:__ length of centre sequence  
__Codomain__: _domain_

### GroupFilter
Accepts only points belonging to a set of groups.
```YAML
!GroupFilter
groups: [<int>,<int>,...]
```
__Domain:__ _inherited_  
__Codomain__: _domain_

## Map
Map allows to map coordinates from R^m to R^n.

### IdentityMap
Passes through points.
```YAML
!IdentityMap
```
__Domain:__ _inherited_  
__Codomain__: _domain_

### AffineMap
Implements the affine mapping y=Ax+t.
```YAML
!AffineMap
matrix: #A
  - [<double>, <double>, ...]
  - [<double>, <double>, ...]
  - ...
translation: [<double>, <double>, ...] # t
```
__Domain:__ number of columns of A   
__Codomain__: number of rows of A

Remark: t must be in R^codomain.

### FunctionMap
Implements a mapping described by an ImpalaJIT function.
```YAML
!FunctionMap
map:
  x1: (<arguments>) { <function_body> }
  x2: (<arguments>) { <function_body> }
  ...
```
__Domain:__ number of function arguments  
__Codomain__: number of keys in map (x1,...,xn)

## Switch
Can be used to use select a model based on the requested parameters.
```YAML
!Switch
[<parameter>,<parameter>,...]: <model>
[<parameter>,<parameter>,...]: <model>
...
```
__Domain:__ _inherited_  
__Codomain__: _domain_

# Models
Models are always leaves and define the actual parameters based on a point's position.

## ConstantModel
Assigns a constant value, independent of position.
```YAML
!ConstantModel
parameters:
  <parameter>: <double>
  <parameter>: <double>
...
```
__Domain:__ _inherited_  
__Codomain__: number of parameters

## FunctionModel
Assigns a value using an ImpalaJIT function.
```YAML
!FunctionModel
parameters:
  <parameter>: (<arguments>) { <function_body> }
  <parameter>: (<arguments>) { <function_body> }
...
```
__Domain:__ number of function arguments  
__Codomain__: number of parameters

## PolynomialModel
Assigns a value using a polynomial for every parameter.
```YAML
!PolynomialModel
parameters: [<parameter>, <parameter>, ...]
coefficients:
  #       x^n, ...,        x,        1
  - [<double>, ..., <double>, <double>]
  - [<double>, ..., <double>, <double>]
  - ...
```
__Domain:__ 1  
__Codomain__: length of coefficients sequence

Remark: the i-th row in coefficients belongs to i-th parameter in the parameters sequence.

# Builders
Builders are not components by itself, but build a subtree using available components.

## LayeredModel
Defines parameters at nodes, which are interpolated inbetween nodes.
```YAML
!LayeredModel
map: <map> # Mapping to 1D (root component)
interpolation: (lower|upper|linear) 
parameters: [<parameter>, <parameter>, ...] # order of parameters
nodes:
  - <double>: [<double>, <double>, ...] # key: node position, value: parameter values
  - <double>: [<double>, <double>, ...]
  - ...
```
__Domain:__ 1  
__Codomain__: length of coefficients sequence

Interpolation methods:  
_lower_: Take the value of the lower (smaller) node  
_upper_: Take the value of the upper (larger) node  
_linear_: Linear interpolation

## Include
Includes another configuration file.
```YAML
!Include <filename>
```