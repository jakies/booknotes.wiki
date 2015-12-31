### [3.2 Rendezvous](#Rendezvous)
### [3.3 Mutex](#Mutex)
### [3.4 Multiplex](#Multiplex)
### [3.5 Barrier](#Barrier)
### [3.6 Reusable Barrier](#Reusable%20Barrier)

# Rendezvous

> Given two concurrent threads `A` and `B`, ensure `a1` executes before `b2` and `b1` executes before `a2`.
> ```
> // Thread A
> statement a1
> statement a2

> // Thread B
> statement b1
> statement b2
> ```
    
The solution is to use [Semaphores](../Definitions#Semaphores) for each thread, signaling the self's semaphore first and then waiting on the buddy's semaphore.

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

# Mutex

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

Atomic operations require threads fully execute all of their statements before others that share local data continue running. A simple solution using [Semaphores](../Definitions#Semaphores) would be to force one thread to complete before another starts, in this case `A` before `B`.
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

# Multiplex
>Generalize the [Mutex](#Mutex) so that there is a limited amount of concurrency allowed, sort of like a throttle.

Since `Thread A` and `Thread B` are the same, call them a `Thread`.

Instantiating the [Semaphore](../Definitions#Semaphore) with a `counter` value equal to `n` will allow `n` number of concurrent `Thread` to be running at once. At any time, the `counter` value will describe how many more `Thread` are allowed to run.

# Barrier
> Generalize the solution for [Rendezvous](#Rendezvous) to allow `n` threads to exist. `n` is a number readable from all threads. No threads can execute `critical point` until all threads execute `rendezvous`, after which all threads may complete.
> ```
> // Thread
> rendezvous
> critical point
> ```

We need an atomic incrementer and a [Semaphore](../Definitions#Semaphore) to first count the number of threads at the rendezvous, then release the floodgates and allow all threads to continue.
```
// Initial condition
n /* number of threads */
count = 0
M = Semaphore(1)
B = Semaphore(0)

// Thread
rendezvous
M.wait()
  count = count + 1
M.signal()

if(count == n)
  B.signal()

B.wait()
B.signal()
critical point
```

# Reusable Barrier
> Rewrite [Barrier](#Barrier) such that the `B` [Semaphore](../Definitions#Semaphore) will cause waiting again after each `Thread`

This is a two-barrier solution that effectively imposes two rendezvous points using two different turnstiles.
```
// Initial condition
n /* number of threads */
count = 0
M = Semaphore(1)
N = Semaphore(1)
B = Semaphore(0)

// Thread
rendezvous
M.wait()
  count = count + 1
M.signal()

if(count == n)
  B.signal()
  N.wait()

B.wait()
B.signal()

critical point

M.wait()
  done = done + 1
  if(done == b)
    B.wait()
    N.signal()
M.signal()

N.wait()
N.signal()
```

# Queue
>Imagine that threads represent ballroom dancers and that two kinds of dancers, leaders and followers, wait in two queues before entering the dance floor. When a leader arrives, it checks to see if there is a follower waiting. If so, they can both proceed. Otherwise it waits. Similarly, when a follower arrives, it checks for a leader and either proceeds or waits, accordingly. Puzzle: write code for leaders and followers that enforces these constraints

Pseudocode looks something like this
```
if follower and leader:
  followers -= 1
  leaders -= 1
if follower:
  followers += 1
if leader:
  leaders += 1
```

It would be wise to use the Barrier class written in Listing 3.12. This class exposes a two-phase barrier.
```
// Initial conditions
L = Semaphore(0)
F = Semaphore(0)

// Ballroom

