# Suhas Manjunath

Senior manager of software development at Amazon, in Seattle. I lead teams
that build AI, data, and observability platforms.

**TLDR.** These are the small version of problems I keep meeting at work.
Each one says what it will not do.

## Pinned

| | Read it if | What you get |
|---|---|---|
| [keeper-budget](https://github.com/gmsuhas/keeper-budget) | a Keeper is sized by its steady state | the entries one insert keeps, and the burst that overruns them |
| [sentinel-contract](https://github.com/gmsuhas/sentinel-contract) | a restart is being treated as a recovery | `recovered`, `failed`, `incomplete`, `unsafe`, or `handover`, and missing evidence stays incomplete |
| [ramp](https://github.com/gmsuhas/ramp) | you cannot tell whether the new version is the one failing | the version written on the request, and a count the same day |
| [otl](https://github.com/gmsuhas/otl) | a trace stops short of the thing that broke | one trace from a text log, and a span left open stays open |
| [veto](https://github.com/gmsuhas/veto) | a review gives a different answer the second time | `pass`, `fail`, or `watchlist`, and a missing number fails |
| [rehearse](https://github.com/gmsuhas/rehearse) | a timed-out write may already have succeeded | the state a retry leaves in a local AWS Emulator, and a broken path that fails |

## Also here

| | Read it if | What you get |
|---|---|---|
| [ami-age](https://github.com/gmsuhas/ami-age) | a patching report stays red no matter how fast the team moves | which patching path a node should be on, and how old the finding is when the last node is done |
| [one-statement](https://github.com/gmsuhas/one-statement) | two groups each draw the service dashboard | one statement of the four questions, written for both dashboards |
| [playyard](https://github.com/gmsuhas/playyard) | a day disappears because nobody wrote it down | a day added up by where the time went |
| [attribute-promotion](https://github.com/gmsuhas/attribute-promotion) | an attribute column is added because the key is common | the query cost against the storage, and the case where the column loses |
| [suhas-payoff-rate](https://github.com/gmsuhas/suhas-payoff-rate) | the inflation discount on a mortgage is quoted twice | the return that ties paying it off early, and the discount counted once |

The state of the Keeper work, including what is still open, is on the [project board](https://github.com/users/gmsuhas/projects/2).

I am on [LinkedIn](https://www.linkedin.com/in/gmsuhas).
