# Membership Functions

### Trapezoid
a is the left most x value at 0.

b is the mid left x value at 1.

c is the mid right x value at 1.

d is he right most x value at 0.

```csharp
var membershipFunction = new TrapezoidMembershipFunction("name", a, b, c, d);
```

### Triangle
```csharp
var membershipFunction = new TriangleMembershipFunction("name", a, b, c);
```

### Gaussian
```csharp
var membershipFunction = new GaussianMembershipFunction("name", c, tou);
```

### Composite
```csharp
var membershipFunction = new CompositeMembershipFunction("name", leftFunction, rightFunction, midPoint);
```
