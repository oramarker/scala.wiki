## Why implicit
1. It addresses the third party library integration issue, it can be used when working with two bodies of code that were developed separately, thus each may have its own way to represent the same concept
2. It can be used to "add" new method to an existing classes, even it is final.

## How it works:
You write down obj.doIt where obj doesn't have a member named doIt
before giving up, compiler tries to insert conversions that apply to the obj, converting it to a type that has a doIt member

## Usages
1.Implicit conversion to an expected type
```scala
```
2. Implicit conversion to an receiver type
```scala
// use an instance of one type as if it was an instance of some other type
class Rational(n: Int, d: Int) {  // existing class (from page 155)
  // ...
  def + (that: Rational): Rational = ...
  def + (that: Int): Rational = ...
}

// the two overloaded methods allow you to:
val oneHalf = new Rational(1, 2)  // Rational = 1/2
oneHalf + oneHalf  // Rational = 1/1
oneHalf + 1  // Rational = 3/2

// but:
1 + oneHalf  // error: overloaded method value + (of Int) cannot bi applied to Rational

// so:
implicit def intToRational(x: Int) = new Rational(x, 1)

1 + oneHalf  // Rational = 3/2

/*
 * 1. the compiler first tries to type check the expression '1 + oneHalf' as it is
 * 2. this fails because none of Int's '+' methods takes a 'Rational' argument
 * 3. compiler searches for an implicit conversion from 'Int' to another type 
 *    that has a '+' method which can be applied to a 'Rational'
 * 4. it finds 'intToRational' and wraps 1 in the 'intToRational' call:
 */
intToRational(1) + oneHalf
```
