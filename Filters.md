Filters accept only a subsets of points and allows for the spatial partitioning of models.

# Any
Any mostly serves as a root node and accepts every point and every group.
```YAML
!Any
```
__Domain:__ _inherited_  
__Codomain__: _domain_  
[example](https://github.com/SeisSol/easi/blob/3f5783097808c486962fe8fa253f7738db3cfacb/examples/1_groups.yaml#L1)  

# AxisAlignedCuboidalDomainFilter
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

# SphericalDomainFilter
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

# GroupFilter
Accepts only points belonging to a set of groups.
```YAML
!GroupFilter
groups: [<int>,<int>,...]
```
__Domain:__ _inherited_  
__Codomain__: _domain_  
[example](https://github.com/SeisSol/easi/blob/master/examples/120_sumatra.yaml#L7)  

# Switch
Can be used to use select a component based on the requested parameters.
```YAML
!Switch
[<parameter>,<parameter>,...]: <component>
[<parameter>,<parameter>,...]: <component>
...
```
__Domain:__ _inherited_  
__Codomain__: _domain_  

If all parameters to be defined in a file can be defined using the same mapping, then no "!Switch" is required ([example](https://github.com/SeisSol/easi/blob/master/examples/0_constant.yaml)).  
On the other hand, if the parameters are not defined using the same mapping, the file will start with a "!Switch". This is the case in this 
[file](https://github.com/SeisSol/easi/blob/master/examples/120_sumatra.yaml#L1):  
[mu_d, mu_s, d_c] are defined using a "!ConstantMap" and [cohesion, forced_rupture_time] using a "!FunctionMap".  
