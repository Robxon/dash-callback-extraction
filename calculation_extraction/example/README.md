# Worked example - keeping the last valid calculation

[Calculation workflow](../README.md) · [Adapter source](adapter.py) · [Store contract](../STORE_CONTRACT.md)

What should the next calculation use as its baseline after two invalid submissions? This small, standalone example keeps the last successful result and displays the latest validation message. It uses only the Python standard library. You can run it without Dash or a coding agent.

## Run the example

From the top of the checkout, enter the **workflow directory** once. If you already have `calculation_extraction/` open, skip the first command. Use Python 3 (or `python3` if that is your interpreter).

```sh
cd calculation_extraction
python example/adapter.py
python -m unittest discover -s example -v
```

The first script prints four JSON events, one per line. The tests cover the adapter and the shared store contract. Neither command needs your application files.

## Read the four events

The script passes `adjustment=3` and `triggered_id="calculate-button"` on every call. Read `total` and `delta` under `results["April"]`. Each publication gets a fresh revision, so the exact IDs will vary.

| Quantity | Status | Total | Delta | Error message |
| --- | --- | ---: | ---: | --- |
| `10` | success | 13 | `null` | `null` |
| `-1` | error | 13 | `null` | Quantity cannot be negative. |
| `None` | error | 13 | `null` | Enter a whole quantity. |
| `15` | success | 18 | 5 | `null` |

The final delta is `18 - 13 = 5`. The two rejected submissions changed the message but never replaced the baseline. A rejection before the first success would have no result to retain.

## Trace a call

1. [`calculate()`](adapter.py) receives the prior calculation and an explicit trigger. Only the button applies the adjustment. The function returns a plain column dictionary.
2. [`publish()`](adapter.py) reads the previous snapshot, calls the calculation and wraps the result or validation error in an `events-v1` message. Its `prior_mode` parameter controls how it **reads** history. The demo always **publishes** an event.
3. [`store_contract.py`](store_contract.py) checks the wrapper and calls the example's field validator. This demo discards damaged history. Choose the appropriate policy for your own application during planning.

[The adapter tests](test_adapter.py) also exercise a repair triggered by `orders-table`. With the same quantity of 15, that call skips the adjustment and returns a total of 15 and a delta of 2. [The contract tests](test_store_contract.py) cover repeated errors, revisions and malformed records.

## Apply the idea to your app

The demo combines the engine and adapter in one file for inspection. The [extraction prompt](../PROMPT.md) normally produces separate `engine.py` and `callbacks.py` files. Use your own validated engine and original callback when continuing to the visualization workflow. The weekly orders demo has a different schema and cannot consume this April snapshot.
