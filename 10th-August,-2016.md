## Snap Motion primitives

In my last meeting with Max and Venkat, we decided to drop the island heuristic idea and instead use snap motion primitives to drive search towards the escapes from local minima.

Current issue:

* I want to use mean shift to find out the cluster centers (as there could be multiple escapes from the same local minima which means there could be many nearby points having similar escape times). Using clustering ensures we get one point corresponding to one local minimum.

 However the problem I am facing is that the cluster center can be an arbitrary point in space and not necessarily  outside the local minima. In extreme cases, it could totally mislead the search. Hence, I think simply sorting the points and using them as snap motion primitives is a better idea.