# bidama-kansuu

kansuu (関数): function combinators — compose, pipe, flip

kansuu (関数): a blue bidama: function combinators — compose, pipe, flip

## Use

In a project's Bluefile:

```
source("bidama-kansuu", "github:pleme-io/bidama-kansuu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kansuu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kansuu/kansuu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kansuu` with its history.
