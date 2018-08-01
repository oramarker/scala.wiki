Scala Array

```scala
//1. Construct directly, syntactic sugar: Array.apply(x:T,xs:T*):Array[T]
    val arr1 = Array(1,2,3)

    //2 Declare an array with two elements
    val arr2 = new Array[Int](2)
    arr2(0)= 10
    arr2(1) = 9
    arr2.foreach(x=>print( x + " "))


    //3. From range of integers
    val arrRange = Array.range(20,15,-2)
    arrRange should be (Array(20,18,16))

    //4 .iterate

    //5. fill: file(n:Int)(elem: =>T):Array[T]
    Array.fill(5)("x").shouldBe(Array("x","x","x","x","x"))
    val fillFunc = (x:Int)=>x*x
    Array.fill(2)(fillFunc(3)).shouldBe(Array(9,9))
    // fill(n1:Int,n2:Int(e:=>T)
    Array.fill(2,3)("a") shouldBe(Array(Array("a","a","a"),Array("a","a","a")))

    //6. iterate:iterate(start:T,len:Int)(f: T=>T)
    Array.iterate(12,5)(x=>x+2) should be(Array(12,14,16,18,20))

    // 7. Declare multiple dimensional array:ofDim[T](n1:Int,n2:Int)
    val arr2Dim = Array.ofDim[Int](2,3)
    arr2Dim.length should be (2)
    arr2Dim(0).length should be(3)

    //8. tabulate[T](n:Int)(f:(Int)=>T) n: length, from values of the function over a range of integer values from 0
    Array.tabulate(3)(x=>"a"+x) should be (Array("a0","a1","a2"))
    // 8.2 tablulate[T](n1:Int,n2:Int(f:(Int,Int) =>T )
    Array.tabulate(3,4)( (x,y) => x + ""+ y) should be (Array(Array("00","01","02","03"),Array("10","11","12","13"),Array("20","21","22","23")))

    // loop
    for(x <- arr2){
      println("x=" + x)
    }
    val arr2DimT = Array.tabulate(3,4)( (x,y) => x + " "+ y)
    for(x <- arr2DimT){
      for(y <- x){
        println(y)
      }
    }

    // concatenation
    val arr3= Array.concat(arr1,arr2)
    arr3 shouldBe(Array(1,2,3,10,9))
```