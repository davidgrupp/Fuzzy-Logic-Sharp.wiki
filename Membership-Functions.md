# Membership Functions
All membership functions y-values are between 0 and 1. The Min and Max methods return the functions min and max x-values.

### Trapezoid
a is the left most x value at 0.

b is the mid left x value at 1.

c is the mid right x value at 1.

d is he right most x value at 0.

```csharp
var func = new TrapezoidMembershipFunction("name", a, b, c, d);
```

### Triangle
```csharp
var func = new TriangleMembershipFunction("name", a, b, c);
```

### Gaussian
```csharp
var func = new GaussianMembershipFunction("name", c, tou);
```

### Composite
```csharp
var func = new CompositeMembershipFunction("name", 
            leftFunction, rightFunction, midPoint);
```
