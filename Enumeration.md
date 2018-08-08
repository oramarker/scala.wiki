
```scala
/**
 1. 'Value' is an inner class of 'Enumeration'
 2. 'Value' is also a method of Enumeration that returns a new instance of 'Value' class
 3. Left, Right in the example below is the instance of Enumeration.Value
*/
object Direction extends Enumeration {
  val Left = Value("Left")
  val Right = Value("Right")
}

// to iterate over values:
for (d <- Direction.values) print(d + " ")  // Left Right

// you can get the number of enumeration value by its 'id' method (zero-based):
Direction.Right.id  // Int = 1

// also:
Direction(0)  // Direction.Value = Left
```