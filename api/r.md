# R

**Proof-of-Backtest. Turn a `(spec, data)` pair into a deterministic backtest report *and* a canonical blake3 hash that anyone can recompute byte-for-byte in ten languages — for R. `install.packages("wickraproof", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

```r
install.packages("wickraproof", repos = "https://wickra-lib.r-universe.dev")
```

```r
library(wickraproof)

prover <- wkproof_new()
cmd <- paste0(
  '{"cmd":"prove","spec":{"dataset_ref":"BTCUSDT/1h","strategy":{',
  '"symbol":"BTCUSDT","timeframe":"1h",',
  '"indicators":{"fast":{"type":"Ema","params":[3]},"slow":{"type":"Ema","params":[8]}},',
  '"entry":{"cross_above":["fast","slow"]},"exit":{"cross_below":["fast","slow"]},',
  '"sizing":{"type":"fixed_fraction","fraction":0.95}}},',
  '"data":{"BTCUSDT":[{"time":1,"open":100,"high":101,"low":99,"close":100,"volume":1000}]}}'
)
cat(wkproof_command(prover, cmd), "\n")
# {"engine_version":"…","inputs_hash":"…","report":…,"report_hash":"…"}
cat(wkproof_version(), "\n")
```

## More

- [r-universe](https://wickra-lib.r-universe.dev)
- [Source & examples](https://github.com/wickra-lib/wickra-proof/tree/main/examples/r)
