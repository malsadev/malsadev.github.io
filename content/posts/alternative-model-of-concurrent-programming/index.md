+++
date = '2026-12-21T22:54:37-05:00'
draft = false
title = 'Pipes and Channels'
ShowToc = true
+++



When we think of concurrent programming, we usually think of performance. We use multiple threads to finish a calculation sooner, or we move work to a background thread so the main thread stays responsive. But concurrency is also a way to structure a program: as a set of simple, independent operations that communicate by sending messages to each other.

This way of thinking is nice because:

1. It avoids much of the difficulty of coordinating shared memory, such as locks and race conditions.
2. It lets you express some programs more succinctly, as a graph of concurrent operations.

For concreteness, we'll look at three problems where we can apply this model.

## The Printing Problem
Imagine your documents are laid out as Letter-sized pages, but you have a stack of Legal-sized paper to print them on. How would you print them so that no space on the Legal paper is wasted?
A Legal page is longer than a Letter page, so after printing one Letter page there is still room for the start of the next.

{{< figure src="paper-size.jpg" alt="Different paper sizes" align="center" caption="Figure 1: Letter, Legal and Tabloid paper sizes. Credit: [Church Paper](https://www.churchpaper.com/the-paper-guide-paper-sizes/)." >}}


If you're accustomed to a sequential model, a possible solution could look like the following:
```
input_page = read_letter_paper()
position = 0

infinite loop
    output_page = empty Legal page

    while output_page is not full
        if position == number of lines in input_page   // if input page is used up
            input_page = read_letter_paper()
            position = 0
        end

        output_page.add(input_page[position])
        position = position + 1
    end

    print(output_page)
end
```

If we detach ourselves from sequential thinking, then we can send one line at a time through a channel instead. Using the model depicted in Figure 2, we transform the shape of the problem from managing state to a pipeline of two processes with each having its own simple (and almost stateless) logic.


```mermaid {caption="Figure 2: The printing problem as a graph of concurrent operations."}
flowchart LR
    reader(["Read Letter pages"])
    printer(["Print Legal pages"])
    reader -- "lines..." --> printer
```

The pseudocode below spells out the two nodes in Figure 2. Each one is a loop that runs concurrently with the other!

```
// Read Letter pages
infinite loop
    for each line in read_letter_paper()
        send line
    end
end

// Print Legal pages
infinite loop
    output_page = empty Legal page
    while output_page is not full
        output_page.add(receive line)
    end
    print(output_page)
end
```

## Sieve Primes Problem
Another interesting problem you can look at using this model is the Sieve algorithm for generating primes. The typical way to solve this problem is to pick a limit N and maintain a list of size N which you use to toggle multiples of primes as you iterate through the numbers up to N. Even here, we can avoid managing all this book-keeping and nested loops if we think about the problem as a linear pipeline of concurrent operations.

Figure 3 shows this pipeline. The generator sends every number starting from 2, and each filter drops the multiples of its own prime and passes the rest along. The first number to reach a filter is always the next prime:

```mermaid {caption="Figure 3: The prime sieve as a pipeline of concurrent filters. Based on Russ Cox, [Bell Labs and CSP Threads](https://swtch.com/~rsc/thread/)."}
flowchart TB
    gen(["Generator"])
    f2(["Filter 2"])
    f3(["Filter 3"])
    f5(["Filter 5"])
    more(["..."])
    gen -- "2, 3, 4, ..." --> f2
    f2 -- "3, 5, 7, ..." --> f3
    f3 -- "5, 7, 11, ..." --> f5
    f5 -- "7, 11, 13, ..." --> more
```

For completeness, here is a rough outline for the above-mentioned program.

```
// generator
    start the first filter
    i = 2
    infinite loop
        send i
        i = i + 1
    end

// filter
    prime = receive
    print prime
    start the next filter
    infinite loop
        n = receive
        if n is not a multiple of prime:
            send n
        end
    end
```

As you can see, it's just loops in concurrent executions with a filter. Note that the mechanism for cross-process communication is left out here. It could be pipes, channels, or an on-disk queue.

## Matrix-Vector Multiplication
The examples mentioned thus far have used a simple linear structure but this model is generalizable to any graph structure. For instance, imagine a 3x3 matrix that you want to multiply by a 3D vector. You can think about the problem as a graph that looks like this:

```mermaid {caption="Figure 4: Multiplying a 3x3 matrix A by a vector x as a grid of concurrent operations."}
block
    columns 7
    x1(["x₁"]) space x2(["x₂"]) space x3(["x₃"]) space:2
    space:7
    a11["× a₁₁"] space a12["× a₁₂"] space a13["× a₁₃"] space y1(["y₁"])
    space:7
    a21["× a₂₁"] space a22["× a₂₂"] space a23["× a₂₃"] space y2(["y₂"])
    space:7
    a31["× a₃₁"] space a32["× a₃₂"] space a33["× a₃₃"] space y3(["y₃"])
    x1 --> a11
    a11 --> a21
    a21 --> a31
    x2 --> a12
    a12 --> a22
    a22 --> a32
    x3 --> a13
    a13 --> a23
    a23 --> a33
    a11 --> a12
    a12 --> a13
    a13 --> y1
    a21 --> a22
    a22 --> a23
    a23 --> y2
    a31 --> a32
    a32 --> a33
    a33 --> y3
```

## Conclusion
Admittedly, the problems mentioned here are not complex enough to warrant the overhead for the clarity that the model provides but remember that what we're eliminating here is the shared bookkeeping, since each operation keeps only its own small piece of state. This can be a huge win in production systems in terms of maintainability. What's important here is the model, because it's transferable.
