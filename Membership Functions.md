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

### Rectangle
![](http://i.imgur.com/SbOU46X.jpg?1)

```csharp
var func = new RectangeMembershipFunction("name", a, b, c);
```

### Gaussian
The gaussian membership function uses the following equation: ![](http://i.imgur.com/J8orLKI.jpg)

[View it on wolframealpha](http://www.wolframalpha.com/input/?i=e%5E%28%28-1%2F2%29%28%28x-50%29%2F20%29%5E2%29+for+x+%3D+0+to+100+)

![](http://i.imgur.com/gHA0pe5.jpg?1)

```csharp
var func = new GaussianMembershipFunction("name", c, tou);
```

### Generalized Bell
The generalized bell membership function uses the following equation: ![](http://i.imgur.com/VGtOuX8.jpg)

[View it on wolframealpha](http://www.wolframalpha.com/input/?i=1%2F%281%2B%28Abs%28%28x-50%29%2F15%29%29%5E6%29+from+-20+to+100)

![](http://i.imgur.com/D6vwFXr.jpg?1)

```csharp
var func = new BellMembershipFunction("name", a, b, c);
```

### S-Shaped and Z-Shaped
The s-shaped and z-shaped membership function uses the following equations: ![](http://i.imgur.com/vgbLZJT.jpg) and ![](http://i.imgur.com/LPZcE2C.jpg)

[View it on wolframealpha](http://www.wolframalpha.com/input/?i=%28%28tanh%28%28x-50%29%2F10%29%29%2B1%29%2F2+from+-10+to+100)

S-Shaped:

![](http://i.imgur.com/mTxQPKZ.jpg)

Z-Shaped:

![](http://i.imgur.com/mmS15MH.jpg)
```csharp
var Sfunc = new SShapedMembershipFunction("name", a, b);
var Zfunc = new ZShapedMembershipFunction("name", a, b);
```

### Composite
```csharp
var func = new CompositeMembershipFunction("name", 
            leftFunction, rightFunction, midPoint);
```