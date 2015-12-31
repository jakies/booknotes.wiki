# Definitions
#### [Semaphores](#Semaphore) &mdash; *Used for organizing concurrency*
***
# Semaphore
A Semaphore object allows custom execution order between concurrent threads.

Its implementation has a `private int counter 0`, a `public int signal()` which increments then returns `counter`, and a `private int wait()` which decrements then returns `counter`.

Below is a table describing behavior of a pool of threads using one Semaphore instance. `this` refers to the thread calling the method, while `n` refers the the value returned by the method (after the value change).

||`n < 0`|`n >= 0`|
|:--|:--|:--|
|`signal()`|`this` continues<br>`1` wakes<br>`n` wait|`this` continues<br>`0` wait|
|`wait()`|`this` waits<br>`n` wait|`this` continues<br>`0` wait|

*continues* is to stay running, *wait* is to go from running to paused, *wakes* is to go from paused to running, and *wait* is to stay paused.
