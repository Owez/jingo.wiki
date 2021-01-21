## Example

Here's a simple example of a functioning program using Jingo, with some of the basic syntax of this language used. It uses the [Fibonacci numbers](https://en.wikipedia.org/wiki/Fibonacci_number) with a spin 👐

```none
class FibNum;

fun FibNum.new(num) {
    this.num = num;
}

fun FubNum.calc(this, left, right) {
    this.num = left.num + right.num;
}

fun main() {
    var mut left = FibNum.new(0);
    var mut right = FibNum.new(1);

    var calc_to = 100;

    for _ in 0..calc_to {
        var tmp = FibNum.calc(left, right);

        left = right;
        right = tmp;
    }
}
```

As you may see, Jingo is a class-based (i.e. OOP) language. The syntaxical design is intended to be similar in parts to [Rust](https://en.wikipedia.org/wiki/Rust_(programming_language)) with some high-level design stemming from [Python](https://en.wikipedia.org/wiki/Python_(programming_language)).

## General syntax

Here are some of the key features/constructs of the syntax used:

- Class-based OOP
- Dynamic
- Expression-centric; everything is an expression