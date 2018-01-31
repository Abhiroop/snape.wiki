
The principal motivation of the project is to take the central data structures of

1. Repa(Numeric computations) https://hackage.haskell.org/package/repa
2. Hmatrix(Linear algebra) https://hackage.haskell.org/package/hmatrix
3. Accelerate(GPU computations) https://hackage.haskell.org/package/accelerate
4. Frames(Data Frames) https://hackage.haskell.org/package/Frames
5. Plain Haskell Data Structures

and provide the programmer with the ability to parallelize computations on these data structures, across huge workloads, which **DO NOT FIT IN A SINGLE MACHINE.**

Machine Learning, Data Science etc involves large scale parallel computations, which have very nice single machine support in Haskell. For memory intensive programs ranging from numerical computations, scientific computations, computer vison to GPU based workloads, there exists various Haskell libraries to facilitate them(as mentioned above). Similarly it has some great libraries to handle single machine streaming problems like Conduit, Pipes, Streamly etc. A look at the current state of Haskell ecosystem[1] will show you the lack of a system like scalding or spark on JVM or Dask in Python.

This library attempts to provide a **Unified DSL for Concurrency and Parallelism** which can be used to program across various types of *heterogenous* workloads. The current assumption behind the system is that the workload is big enough that splitting, chunking and replicating it across various machines would give a general gain in performance. This assumption might be relaxed as I design more friendly wrappers and DSL support for single machine parallelism.

This library provides a distributed scheduler as well as a thin wrapper around the above mentioned libraries to facilitate distributed as well as (in the future) single machine computations.

It attempts to port something like http://dask.pydata.org/en/latest/ to the Haskell ecosystem.

Projects like Dask make the default assumption of side effect free pure functions to enable the parallelizing, however we get most of that for free in Haskell. The principal lacking component is a distributed scheduler.
And we can copy a lot of optimizations from the Spark scheduler.

One of the major motivations is to give data scientists a chance to parallize their workload for free in a language with static gurantees. The aim is also to create a thin python like DSL for laymen and non-programmers. Haskell's laziness gives huge gains within single machine systems. We prncipally have to make sure that the task distribution is fair and faul tolerant, the rest is handled by the other libraries.

[1] https://github.com/Gabriel439/post-rfc/blob/master/sotu.md#distributed-programming