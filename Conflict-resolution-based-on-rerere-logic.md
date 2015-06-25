This page is for my purpose only, it's not a public documentation. I just need to write things down.

Given a conflict between refs A0 and B0. A simple merge gives a working tree W0 in a conflict state (with conflict markers <<<<<<< ======= >>>>>>>). Let's call R the merge commit resulting of the merge between A0 and B0.

The resolution R will be stored under a ref that needs to identify the conflict so it will be easily found and reused. The working tree will be different between W0 the moment where a new merge will be computed, let's call this working tree W1.