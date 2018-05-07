# Summary of available components

Maps: 
[ConstantMap](https://github.com/SeisSol/easi/wiki/Maps#constantmap), 
[IdentityMap](https://github.com/SeisSol/easi/wiki/Maps##identitymap), 
[AffineMap](https://github.com/SeisSol/easi/wiki/Maps##affinemap), 
[PolynomialMap](https://github.com/SeisSol/easi/wiki/Maps##polynomialmap), 
[FunctionMap](https://github.com/SeisSol/easi/wiki/Maps##functionmap), 
[ASAGI](https://github.com/SeisSol/easi/wiki/Maps##asagi), 
[SCECFile](https://github.com/SeisSol/easi/wiki/Maps##scecfile), 
[EvalModel](https://github.com/SeisSol/easi/wiki/Maps##evalmodel) and 
[SpecialMap](https://github.com/SeisSol/easi/wiki/Maps##specialmap)  
Filter:
[Any](https://github.com/SeisSol/easi/wiki/Filters#Any), 
[AxisAlignedCuboidalDomainFilter](https://github.com/SeisSol/easi/wiki/Filters#axisalignedcuboidaldomainfilter), 
[SphericalDomainFilter](https://github.com/SeisSol/easi/wiki/Filters#sphericaldomainfilter), 
[GroupFilter](https://github.com/SeisSol/easi/wiki/Filters#groupfilter) and 
[Switch](https://github.com/SeisSol/easi/wiki/Filters#switch)  
Builders:
[LayeredModel](https://github.com/SeisSol/easi/wiki/Builders#layeredmodel) and 
[Include](https://github.com/SeisSol/easi/wiki/Builders#include)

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


