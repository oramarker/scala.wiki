Stream is a lazy version of List.
### Creation
```scala
import scala.collection.immutable.Stream
import scala.collection.immutable.Stream.cons

// 0. Empty stream
val emptyStream: Stream[Int] = Stream.empty[Int]
//1. #:: stream cons
val stream = 1 #:: 2 #:: 3 #:: Stream.empty
val stream2: Stream[Int] = cons(1, cons(2, cons(3, Stream.empty) ) )

//2. range to stream
val s2 = (1 to 10).toStream
// 3. List to stream
val sFromList= List(1,2,3).toStream
// 4. Infinite stream
def inifiniteNumberStream(number: Int): Stream[Int] = Stream.cons(number, inifiniteNumberStream(number + 1))
val first20 = inifiniteNumberStream(1).take(20)
// 5. From iterate function : Stream.iterate(x:T)(T=>T)
def sFromiterate:Stream[Int] = Stream.iterate(0)(x=>x+1) //
// 6. From int:from(start:Int,step:Int)
val sInt = Stream.from(10,-1)
// 7. Fill
val count = 10
val filFun :String =>String = (x:String) => x
val sFill = Stream.fill(count)(filFun("a"))
```

### Transformation method: action won't trigger any evaluation
```scala
// filter,map,take(no outOfIndexException even n > count)
val stream = 1 #:: 2 #:: 3 #:: Stream.empty
val streamGreatThan2 = stream.filter(_ > 2)
val streamDouble = stream.map( _ * 2)
val stremFirst3 = stream.take(3)
```
### Strict method
```scala
// size,sum,max
val total = stream.size
val sum = stream.sum
val max = stream.max
```

