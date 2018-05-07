Builders are not components by itself, but build a subtree using available components.

# LayeredModel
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

# Include
Includes another configuration file.
```YAML
!Include <filename>
```  
[example](https://github.com/SeisSol/easi/blob/master/examples/f_120_sumatra.yaml#L24)