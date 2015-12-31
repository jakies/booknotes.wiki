#Definitions
###Semaphore
A Semaphore object allows custom execution order between concurrent threads.

Its implementation has a `private int counter 0`, a `public int signal()` which increments then returns `counter`, and a `private int wait()` which decrements then returns `counter`.

Below is a table describing behavior of a pool of threads using one Semaphore instance. `this` refers to the thread calling the method, while `n` refers the the value returned by the method (after the value change).

||`n < 0`|`n >= 0`|
|:--|:--|:--|
|`signal()`|`this` continues<br>`1` wakes<br>`n` wait|`this` continues<br>`0` wait|
|`wait()`|`this` waits<br>`n` wait|`this` continues<br>`0` wait|

*continues* is to stay running, *wait* is to go from running to paused, *wakes* is to go from paused to running, and *wait* is to stay paused.

### 3.2 Rendevous

> Given two concurrent threads `A` and `B`, ensure `a1` executes before `b2` and `b1` executes before `a2`.
> ```
> // Thread A
> statement a1
> statement a2

> // Thread B
> statement b1
> statement b2
> ```
    
The solution is to use Semaphores for each thread, signaling the self's semaphore first and then waiting on the buddy's semaphore.

```
// Thread A
statement a1
A.signal()
B.wait()
statement a2

// Thread B
statement b1
B.signal()
A.wait()
statement b2
```

If one thread waits for the other before signaling, it might take one more thread switch than if they both signal first. Waiting first in both situations creates a **deadlock**.

### 3.3 Mutex

> Given two threads `A` and `B`, ensure their operations are atomic.
> ```
> // Thread A
> count = count + 1

> // Thread B
> count = count + 1
> ```

For clarity, It should be noted that the code expands to look like this, as in `count` has to be read before it is assigned, but the assignment does not always happen directly after the read.
```
// Thread A
temp = count
/* count could change while temp doesnt */
count = temp + 1

// Thread B
temp = count
/* count could change while temp doesnt */
count = temp + 1
```

Atomic operations require threads fully execute all of their statements before others that share local data continue running. A simple solution would be to force one thread to complete before another starts, in this case `A` before `B`.
```
// Thread A
count = count + 1
A.signal()

// Thread B
A.wait()
count = count + 1
```

To enable either thread to begin first, we start the semaphore with an internal value of `1`, implying that their are **two** threads running that will use it (the `0th` and `1st`)
```
// Initial Conditions
// M starts at a counter of 1
M.signal()

// Thread A
M.wait()
count = count + 1
M.signal()

// Thread B
M.wait()
count = count + 1
M.signal()
```
The thread that calls `wait` first will continue, but set the semaphore value to 0 preventing other threads from continuing if they also call `wait` before the `signal` is called at the bottom of the thread. 

In this example, the initial `counter` value of the of `M` would equate the number of threads that could run concurrently.