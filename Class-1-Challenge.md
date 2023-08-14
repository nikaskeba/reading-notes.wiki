It is implemented as a method on your array instance.

  let myArray = ['a', 'b', 'c'];
  myArray.forEach( ... )
It takes a callback as a parameter, which in turn receives the value and the iterator, and runs it on every element.

  let myArray = ['a','b','c'];

  myArray.forEach( function(value, i) {
    console.log(i);       // 0, 1, 2
    console.log(value);   // a, b, c
  })

https://codefellows.github.io/code-301-guide/curriculum/class-01/challenges/