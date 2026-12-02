# Multi-Array Queue

A new Queue data structure that inherits the positive properties of array-based Queues
while removing their main drawback: a fixed size.

The Queue is backed by arrays of Objects with exponentially growing sizes, of which all are in use,
but only the first one (with initialCapacity) is allocated up-front.

<img src="https://MultiArrayQueue.github.io/Diagram_MultiArrayQueue.png" height="600">

## Interactive Simulator

[Get acquainted with the new Queue here](https://MultiArrayQueue.github.io/Simulator_MultiArrayQueue.html)

## Javadoc

[BlockingMultiArrayQueue](https://MultiArrayQueue.github.io/javadoc/com/github/MultiArrayQueue/BlockingMultiArrayQueue.html)

[ConcurrentMultiArrayQueue](https://MultiArrayQueue.github.io/javadoc/com/github/MultiArrayQueue/ConcurrentMultiArrayQueue.html)

## Development status

 * Currently (2024) this code is in its early stage and only for academic interest, not for production use.
 * Do not send me Pull Requests - the code is small so I want to maintain it single-handedly.
 * Reviews, tests and comments are welcome.

## Lock-Free Multi-Array Queue

A truly Lock-Free Multi-Array Queue has been developed in 2026, however implemented in a different technology than Java
(because the needed 128-bit Compare-And-Swap (CAS) atomic instruction is not accessible from Java):

[Lock-Free Multi-Array Queue](https://github.com/MultiArrayQueue/LockFreeMultiArrayQueue)

## Wait-Free Multi-Array Queue

On top of the Lock-Free Multi-Array Queue, a Wait-Free Multi-Array Queue has been developed later in 2026,
currently only as a model without a "real" implementation:

[Wait-Free Multi-Array Queue](https://github.com/MultiArrayQueue/WaitFreeMultiArrayQueue)

## Papers

[the original Paper that introduces the Multi-Array Queue](https://MultiArrayQueue.github.io/Paper_MultiArrayQueue.pdf)

[follow-up Paper that describes the Lock-Free and Wait-Free Multi-Array Queues](https://MultiArrayQueue.github.io/Paper_LF_WF_MultiArrayQueues.pdf)

## License

MIT License

