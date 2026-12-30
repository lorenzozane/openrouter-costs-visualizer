# Check your Activity CSV totals

Save the four fictional requests below as `activity.csv`. Open **CSV files** in a fresh tab, drop in the file and leave the model and date filters clear.

```csv
generation_id,created_at,model_permaslug,cost_total,tokens_prompt,tokens_completion,tokens_reasoning,cost_web_search,cost_file_processing,cost_cache,byok_usage_inference
gen-a,2026-11-08 09:30:00,openai/gpt-5.4-mini,0.100,10000,5000,20,0,0,0,0
gen-b,2026-11-08 10:30:00,openai/gpt-5.4-mini,0.020,100,20,5,0.010,0,0,0
gen-c,2026-11-08 11:30:00,openai/gpt-5.4-mini,0.005,120,12,1,0,0,0,0.03
gen-d,2026-11-08 12:30:00,openai/gpt-5.4-mini,0.025,110,15,3,0,0,-0.02,0
```

| Card | Expected value | How the app calculates it |
| --- | ---: | --- |
| Requests | 4 | Counts unique generation IDs across the loaded files |
| Total OpenRouter Cost | $0.1500 | Sums `cost_total` |
| Total Cost | $0.1700 | Starts with Total OpenRouter Cost, adds 1 cent for web search and 3 cents for BYOK, then subtracts the 2-cent cache adjustment |
| Avg Cost / Req | $0.037500 | Divides Total OpenRouter Cost by 4 |

With your own data, check for overlapping exports and active filters first. When a generation ID repeats, the app keeps the first row. **Export synced data (CSV)** produces daily model totals without generation IDs. Use the original per-generation Activity CSV for this check.

## Optional price comparison

If you use [Reduce AI Costs](https://github.com/cheaper-inference/reduce-ai-costs), you can check how much of the same file it can compare against Cheaper Inference rates. Run the command in a directory containing just `activity.csv`. The CLI scans the working directory locally and downloads a public price list. Add `--catalog FILE` to use a local price snapshot offline.

```sh
reduce-ai-costs --usage activity.csv --format openrouter --json
```

With v1.4.0 and a price for `gpt-5.4-mini`, `coverage.requests` is 4 and `coverage.knownUsd` matches **Total OpenRouter Cost** (15 cents). Only `gen-a` contributes to `coverage.comparedUsd` (10 cents). The other rows include a web search charge, BYOK usage or a cache adjustment without the cached token count. Check each row's `issues` before applying a price comparison to a larger bill.
