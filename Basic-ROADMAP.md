Initial
1. Build a centralized scheduler with n workers which is monitored by the central scheduler. The central scheduler is the SPOF.
2. Build a graph specification or an IR to which all the haskell functions are decomposed to.
3. Allow work stealing between workers.
4. Allow for ordering and constraints among tasks.

Further
1. Decentralized scheduler. This would involve the state graph replication hence consensus. Time consuming.
2. Allow GPU and other backends.
3. Integrate with repa, frames(data frame in Haskell)
4. Optimizations.