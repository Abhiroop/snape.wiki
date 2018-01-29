
The principal motivation of the project is to port something like http://dask.pydata.org/en/latest/ to the entire Haskell ecosystem.
A look at https://github.com/Gabriel439/post-rfc/blob/master/sotu.md#distributed-programming will show you the lack of a system like
scalding or spark in Haskell. Haskell has one some really good high performance parallel programming libraries like repa, parallel etc
Similarly it has some great libraries to handle single machine streaming problems like Conduit, Pipes, Streamly. It principally lacks
a distributed processing library something the likes of Spark on JVM  or Dask on Python.

Projects like Dask make the default assumption of side effect free pure functions to enable the parallelizing, however we get most of that
for free in Haskell. The principal lacking component is a distributed scheduler(which I have started work on https://github.com/Abhiroop/snape)
And we can copy a lot of optimizations from the Spark scheduler.


One of the major motivations is to give data scientists a chance to parallize their workload for free in a language with static gurantees. The aim is also to create a thin python like DSL for layman programmers. Haskell's laziness gives huge gains within single machine systems. We prncipally have to make sure that the task distribution is fair and faul tolerant, the rest is handled by the other libraries.