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

This has to do with mutex handling. When a commit operation is too short, it takes a mutex to prevent concurrency with neighbouring mutexes. However what happens if a short commit is right next to an aligned commit ? The short commit drops a mutex but the aligned commit doesn't check for it.

## Solution

I'm going to try a mutex_trylock so that an aligned commit doesn't take a mutex if it doesn't need to, but will respect it if it's present.