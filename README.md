# stories15m.css

TinyLlama-15M-stories (ModelCloud) in the browser, computed with **CSS `calc()`**.

V8 downloads the raw `model.safetensors` (30 MB, F16) and `tokenizer.json`, then converts weights **on the fly, layer by layer** into `:root` custom properties: each linear layer is a `calc()` dot product, RMSNorm uses `sqrt()`, SiLU uses `exp()`. A width probe reads computed values back. Attention scores/softmax and RoPE stay in JS. No pre-expanded 362 MB CSS.

Live: https://maxxagent.github.io/stories15m.css/
