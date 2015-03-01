API
===

The following documentation describes the statements and modifiers that are possible to use with OpenScad2D.


  * [Primitives](#Primitives)
      * [Circle](#Circle)
      * [Rectangle](#Rectangle)
      * [Path](#Path)
  * [Modifiers](#Modifiers)
      * [Translate](#Translate)
      * [Rotate](#Rotate)
      * [Scale](#Scale)
  * [Scope Modifiers](#Scope Modifiers)
      * [Translate](#Translation Scope)
      * [Rotate](#Rotation Scope)
      * [Scale](#Scale Scope)
      * [Hull](#Hull Scope)
      * [Union](#Union)
      * [Difference](#Difference)
      * [Intersection](#Intersection)
## Primitives

### Circle

```OpenSCAD
circle( <radius>, [<resolution>] );
circle( r=<radius>, [$fn=<resolution>] );
circle( radius=<radius>, [$fn=<resolution>] );
```

### Rectangle

```OpenSCAD
rect( <width>, <height>] );
rect( w=<width>, h=<height>] );
rect( width=<width>, height=<height>] );
```

### Path

Not yet implemented!

```OpenSCAD
path( <x1>, <y1>, <x2>, <y2>, ... );
```


## Modifiers

Modifiers influence the following statement

### Translate

```OpenSCAD
translate( <x>, <y> );
translate( x=<x>, y=y );
```

### Rotate

```OpenSCAD
rotate( <angle>, [<origin x>], [<origin y>], [<use radian>] );
rotate( a=<angle>, [x=<origin x>], [y=<origin y>], [rad=<use radian> );
rotate( angle=<angle>, [xorigin=<origin x>], [yorigin=<origin y>], [use_radian=<use radian> );
```

### Scale

```OpenSCAD
scale( <x>, <y> );
scale( x=<x>, y=y );

### Simplify
Produces a simplified geometry using the Douglas-Puecker algorithm.
Coordinates of the simplified geometry will be no more than the tolerance distance from the original. 
Unless the topology preserving option is used, the algorithm may produce self-intersecting or otherwise invalid geometries.

```OpenSCAD
simplify(1, False)
circle(30);
```


## Scope Modifiers

Scope Modifiers influence all it's child statements.


### Translation Scope

```OpenSCAD
translate(5, 10) {
  rect(10, 10);

  circle(30);
}
```

### Rotation Scope

```OpenSCAD
rotate(45) {
  rect(10, 10);

  circle(30);
}
```

### Scale Scope

```OpenSCAD
scale(1, 2) {
  rect(10, 10);

  circle(30);
}
```

### Hull Scope

```OpenSCAD
hull() {
  rect(10, 10);

  circle(30);
}
```

### Union

```OpenSCAD
union() {
  rect(10, 10);

  circle(30);
}
```

### Difference

```OpenSCAD
difference() {
  rect(10, 10);

  circle(30);
}
```

### Intersection

```OpenSCAD
intersection() {
  rect(10, 10);

  circle(30);
}
```
