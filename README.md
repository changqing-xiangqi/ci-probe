# ci-probe

CI probe for the Changqing xiangqi engine, an open-source (MIT) Chinese chess
engine developed in the open at
https://github.com/18272100491bb-gif/changqing-xiangqi-engine

This repo contains no engine code and plays no games. It runs one tiny job
that prints the runner's CPU/memory and a ~10 second single-core benchmark,
so we can check whether a new CI provider's runners accept work at all and
what the machines actually look like before trusting them with real jobs.

Engine validation matches live on our existing open-source CI. If this
provider joins that rotation, the workload would be sharded self-play
matches, a few hundred games at a time, each shard a short CPU job — the
same thing we told support in writing before running anything.
