# Cost and Prices

**Cost in GTT is the API list price of each call.** Subscription plans don't publish how much each token weighs in
the limit, but API prices weigh model, output and cache the same way plans do, so they rank the expensive prompts
well. The dashboard calls it "API-equivalent cost".

## How a call is priced

1. **Reported spend wins.** When a tool records what a call really cost (OpenCode, Cline, Aider, Goose, Hermes,
   Pi when the provider reported it), that value is used.
2. **Otherwise the price table:** `input × price + output × price + cache reads × cache price`, plus cache writes
   at 1.25× (5 minutes) or 2× (1 hour) the input price, as Anthropic bills them. Long-context tiers (GPT-5.6 above
   272K, Grok 4.5 from 200K, MiniMax-M3 above 512K) apply per call from its prompt size. Claude's fast mode applies
   its multiplier.
3. **Unpriced:** models with no price count as 0 and are listed by `gtt prices` and on the Sources page.

Copilot bills premium requests, not tokens; its Claude and GPT calls get the API-equivalent price. Catalog
estimates (Pi's `totalFromProvider: false`) are not treated as real spend.

## Built-in prices

Anthropic (every Claude model), and in `pricing.OTHERS`: GLM (Z.ai), Kimi, MiniMax, Qwen, DeepSeek, GPT and Grok.
Each entry in `gtt/pricing.py` cites its source and the date it was checked. Model ids from different tools are
normalized (`copilot/claude-sonnet-4.6`, `-preview` suffixes, dated ids).

## Adding or overriding prices

Create `prices.json` in the data folder:

```json
{
  "gemini-3.8-flash": {"input": 0.30, "output": 2.50, "cache_read": 0.03},
  "my-local-model": {"input": 0, "output": 0, "cache_read": 0}
}
```

Prices are US$ per million tokens. Keys match the model id exactly first, then as a substring. Your prices override
the built-in ones; `gtt serve` picks the change up on the next page load.
