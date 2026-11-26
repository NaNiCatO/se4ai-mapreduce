# Reflection

Name:

Answer each question in 2–3 sentences.

**1. In Task 1, what did the shuffle do with the pairs your mapper produced? Why can the reducer only run once all mappers have finished?**

> The shuffle grouped the 33,665 `(path, 1)` pairs from all partitions by key, giving 719 groups, one per image. A reducer can only run once all mappers have finished, because any mapper might still produce another pair for its key, and reducing early would give a total that is too low.

**2. In Task 3, why did the original job give different answers with 1 and 4 workers? Why does moving the de-duplication into the reducer fix it, whatever the number of workers or partitions?**

> The mapper kept a global set, `already_sent`, in each process's memory: with 1 worker all partitions shared it, but with 4 workers each process had its own, so the result depended on how the engine split the work and not only on the data. With de-duplication in the reducer, the mapper depends on one line only, and the reducer receives all pages for an hour after the shuffle. `len(set(values))` therefore gives the same answer for any number of workers or partitions.

**3. The photo service from the lecture releases a new object-detection model and must re-tag 4 trillion stored photos. Which part of that job is the map step, is there a reduce step, and why would you run the computation on the machines that store the photos?**

> The map step runs the new model on one photo and outputs that photo's tags, because every photo is independent. There is no real reduce step, since no result needs to be combined across photos, so it is a map-only job. Running it on the machines that store the photos is better because the photos are far bigger than the model: sending the small model to the data is cheaper than moving trillions of photos over the network.
