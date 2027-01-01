# Snehank Labade
 
I work on chess engines and LLM inference, mostly on speed and on bugs that fail without an error. I study cybersecurity at VIT Chennai.
 
## Merged
 
**[Stockfish](https://github.com/official-stockfish/Stockfish)** (C++)
- [Non-PIE builds on x86-64 Linux](https://github.com/official-stockfish/Stockfish/commit/2d204f9): lets the engine index its static tables directly. About 0.4% faster on BMI2, and passed a 196,000-game test.
- [One threshold for full depth reductions](https://github.com/official-stockfish/Stockfish/commit/c6aff5f): merges two nearly identical search thresholds. Passed at short and long time controls.
- [Simpler history consistency multipliers](https://github.com/official-stockfish/Stockfish/commit/69c51ed): replaces a tuned lookup table with a linear formula. Passed at short and long time controls.
 
**[Reckless](https://github.com/codedeliveryservice/Reckless)** (Rust)
- [Syzygy paths with spaces](https://github.com/codedeliveryservice/Reckless/pull/1149): tablebase folders with a space in the path were rejected as an unknown option.
 
## In review
 
- **PyTorch** [#210861](https://github.com/pytorch/pytorch/pull/210861): saving the same weights on Linux and macOS produced different files.
- **vLLM** [#77651](https://github.com/vllm-project/vllm/pull/77651): mistyped layers in `--kv-cache-dtype-skip-layers` were ignored, so those layers stayed quantized.
- **SGLang** [#63563](https://github.com/sgl-project/sglang/pull/63563): an unusable KV cache scale file was logged as loaded.
- **SciPy** [#27419](https://github.com/scipy/scipy/pull/27419): assigning a column to a sparse COO array filled the wrong axis.
 
## Projects
 
- **[kvdrift](https://github.com/xSnehank/kvdrift)** measures how much accuracy an LLM loses when its KV cache is compressed, with confidence intervals. On vLLM 0.35.0, it caught Qwen2.5-1.5B falling from 99.4% to 0.6% correct with an fp8 cache. Leaving the first layer uncompressed brought it back to 98.7%.
- **[CanaryNet Lite](https://github.com/Rudraunsh11/w1rt)** is an SSH honeypot that plants fake credentials and tags what visitors try with MITRE ATT&CK techniques. Built with two teammates at a hackathon.
- **[Groundsoar](https://github.com/xSnehank/groundsoar)** is a voice agent for Windows 11 that sees the screen and controls apps, with speech recognition running locally.
- **[angle-bias-qrng](https://github.com/xSnehank/angle-bias-qrng)** is a random number generator for IBM quantum chips that corrects each qubit's bias before measurement.
 
---
 
Open to CTF teams and work on engines, inference or security: [vsnehank@gmail.com](mailto:vsnehank@gmail.com)
 
