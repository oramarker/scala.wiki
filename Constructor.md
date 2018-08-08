/*
Constructor parameters
var - getter and setter are generated
val - getter generated
no val or var -- not getter and setter generated
private var/val - 
If a field is declared as a var, Scala generates both getter and setter methods for that field.
If the field is a val, Scala generates only a getter method for it.
If a field doesn’t have a var or val modifier, Scala gets conservative, and doesn’t generate a getter or setter method for the field.
Additionally, var and val fields can be modified with the private keyword, which prevents getters and setters from being generated.
*/
```scala
class Person(var name:String)  // generated both getter and setter
class Animal(val name:String) // Only getter
class Bird(name:String) // no getter and setter
class Dog(private var:String) // prevent generate setter and getter, but reassignable
```