<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="CIS-221-82A---5.QUEUE icon"></p>

<div align="center">

# Templated Queue

**A generic C++ queue built on a circular array that grows when full.**

</div>

Coursework: assignment 5 of CIS-221-82A, Data Structures.

## What it does

`Queue<T>` offers `enqueue`, `dequeue`, `first`, `size`, `is_empty`, copy, assignment and comparison. `dequeue` and `first` throw `Underflow` on an empty queue.

## How to build and test

```sh
g++ Queue_T-Test.cpp -o queue_test && ./queue_test
```

`Queue_T.h` includes `Queue_T.cpp`, so do not compile that file separately.

## Credits

Written for the course; the file headers sign the header, implementation and test as my work.
