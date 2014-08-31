# Membership Functions
All membership functions y-values are between 0 and 1. The Min and Max methods return the functions min and max x-values.

### Trapezoid
![](http://i.imgur.com/wOAVFiG.jpg?1)

```csharp
var func = new TrapezoidMembershipFunction("name", a, b, c, d);
```

### Triangle
![](http://i.imgur.com/VNIsjt9.jpg?1)

```csharp
var func = new TriangleMembershipFunction("name", a, b, c);
```

### Gaussian
The gaussian membership function uses the following equation: ![](http://i.imgur.com/J8orLKI.jpg)

[View it on wolframealpha](http://www.wolframalpha.com/input/?i=e%5E%28%28-1%2F2%29%28%28x-50%29%2F20%29%5E2%29+for+x+%3D+50+)

![](http://i.imgur.com/7dBOxcV.jpg?1)

```csharp
var func = new GaussianMembershipFunction("name", c, tou);
```

### Composite
```csharp
var func = new CompositeMembershipFunction("name", 
            leftFunction, rightFunction, midPoint);
```