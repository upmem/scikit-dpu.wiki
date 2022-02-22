## The problem

Two runs with the same data don't end up with an identical tree. However we have to go very deep (depth 7 or more usually) to see that.

At first it only happened with the hardware but not the simulator.

However I have "successfully" managed to reproduce it with the simulator, by running two tree builds without reloading the DPU data.

## Diagnosis

The issue happens during the commit operation. At depth 3 in my tests, the leaves indices are the following after the commit:

```text
[0, 3] [109, 132] [194, 200] [47, 108] [108, 109] [3, 47] [132, 194]
```

And the feature #2 at index 109 is a duplicate of another value, instead of its expected value. The correct value was "eaten" during the commit.

## Hypothesis

This has to do with mutex handling. When a commit operation is too short, it takes a mutex to prevent concurrency with neighbouring commits. But the mutex array doesn't prevent that in case two short commits are side by side.

## Solution

I'm going to try going back to one mutex instead of an array, or also lock the neighbouring indices.

## Result

That's not it.

I can see another problem: the whole mutex array thing implies neighbour (by index) leaves are adjacent in memory, which is not the case.

## Result 2

Yep, that solved the disappearing value issue.
We're still not fully consistent however, more to come.