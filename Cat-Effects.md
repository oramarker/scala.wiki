## Introduction
A value of type IO[A] is a computation which, when evaluated, can perform effects before returning a value of type A.
An IO is a data structure that **represents just a description or specification** of a side effectful computation.

## Referential Transparency and Lazy Evaluation
IO can suspend side effects and is thus a lazily evaluated data type.

## Stack Safety
IO is trampolined in its flatMap evaluation.

## IO.unit == IO.pure(())

## Synchronous Effect: IO.apply 
Sync[IO].delay
```scala
def apply[A](body: => A): IO[A] = ???  
```