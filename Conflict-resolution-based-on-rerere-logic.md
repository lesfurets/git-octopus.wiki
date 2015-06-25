This page is for my purpose only, it's not a public documentation. I just need to write things down.

Given a conflict between refs A0 and B0. A simple merge gives a working tree W0 in a conflict state (with conflict markers <<<<<<< ======= >>>>>>>). Let's call R the merge commit resulting of the merge between A0 and B0.

The resolution R will be stored under a ref that needs to identify the conflict so it will be easily found and reused. The working tree will be different between W0 the moment where a new merge will be computed. Thus, the ref that will hold R needs to identify precisely what's in conflict in W0. We will use the content between conflict markers for that. There's a function in hash-conflict for this purpose, that computes a sha1 of the content between conflict markers.

When a new merge is computed between A1 and B1, it gives a working tree W1. If hash-conflict(W0) = hash-conflict(W1) then we can resolve the conflict by doing a 3-way merge with W0 as the origin, W1 as one side and R as the other side. Note that at this point, the script doesn't have W0 anymore. So it has to be computed again, with an other 3-way merge with a common ancestor of A0 and B0, A0 as one side and B0 as the other side.

This logic is implemented in the native rerere mecanism on a per file base.