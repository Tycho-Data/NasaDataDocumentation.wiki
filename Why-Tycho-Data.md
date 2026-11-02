[Home](Home) / Why Tycho Data

# Why Tycho Data

> What you save by not building it yourself.

You can call NASA directly. Here is what you would take on if you did.

| Task | Doing it yourself | With Tycho Data |
| --- | --- | --- |
| Handle fill values and gaps | Write and test the logic for each source | Done, with quality flags |
| Convert and align units | Write converters, hope they stay right | Done |
| De-duplicate records | Find the edge cases the hard way | Done |
| Grid logic for solar data | Learn the grid, snap, cache | Done |
| Derive size and proximity | Pick formulas, document them | Documented and repeatable |
| Survive upstream outages | Build caching and retries | Built in |
| Notifications | Build polling, matching, signing, delivery | One API call |
| Multiple sources | One client per source | One API, one schema |
| Upstream format changes | Your app breaks | Our versioned contract absorbs it |

## What you get

- **Time back.** Spend it on your product.
- **Consistency.** The same shapes and rules across datasets.
- **Stability.** Versioned endpoints.
- **Transparency.** Documented formulas, named sources, honest gaps.
- **A good cause.** Part of our net revenue funds free access and open-source work.

## When to build it yourself

If you need raw, unprocessed data, or a source we do not cover, go straight to the original. We link to every source on [Data sources](Data-sources).
