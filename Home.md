# easi components
In the following is a list of all components currently available in easi.
Note that components inherit all parameters from their parent components, if not stated otherwise.

# Composite components
Each composite may have a sequence of child components. Composite itself is abstract and may not be instantiated.
```YAML
!ABSTRACT
components:
  - <Component>
  - <Component>
  - ...
```
Remark: Composites must of at least one child component.

## Any
Any mostly serves as a root node and accepts every point and every group.
```YAML
!Any
```

## AxisAlignedCuboidalDomainFilter
Accepts only points inside an axis-aligned bounding box, i.e. when $l_1 \leq x_1 \leq u_1$ and $l_2 \leq x_2 \leq u_2$ and ...
```YAML
!AxisAlignedCuboidalDomainFilter
limits:
  x1: [<double>, <double>] # [l1, u1]
  x2: [<double>, <double>] # [l2, u2]
  ...
```

## SphericalDomainFilter
Accepts only points inside a sphere, i.e. when $||x-c|| \leq r$
```YAML
!SphericalDomainFilter
radius: <double>
centre: [<double>, <double>, ...]
```