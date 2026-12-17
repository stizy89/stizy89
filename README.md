# I build tools for debugging AI runs and untangling notes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./light.svg">
  <img alt="An execution trace branches into a network of linked notes." src="./light.svg" width="100%">
</picture>

I'm exploring how to make an agent's decisions easier to inspect as I build DeepRoots.

- **[Runlight](https://github.com/stizy89/runlight)** — Load a research trace and see why six of eight seconds went to waiting for a retry.
- **[Loose Ends](https://github.com/stizy89/loose-ends)** — Find the three links a note rename broke, right down to the line and column.
