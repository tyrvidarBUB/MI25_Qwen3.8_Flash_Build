# IQ3_S on one MI25 and on two

Same machine, same model, same standard suite. Qwen3.8-Flash-Next IQ3_S, revision `ed59f92082b1e93c0e96d60a8b11aab089b52f09`. Protocol `strata-qwen38-thinking-v1-draft.1`. Engine 0.1.59.1, gfx900 source build, commit `94517b9ab9e7984fc9cdc24df8f33114009ad010`. Thinking on, reasoning effort xhigh. MTP spec 4, int8 KV, ple-io ram, conversation cache off. Both runs started a fresh engine. Sanity checks were 12 of 12 both times. Optional concurrency was not run.

The cards are flashed Instinct MI25s (Radeon Pro WX 9100, Vega 10, gfx900, 16 GB, 170 W cap). The Quadro P2000 only drives the display. `results.json` still names that Quadro, because the benchmark probe checks `nvidia-smi` first and the MI25 product-name files are empty. The README in each folder names the card that actually ran the model.

| | One MI25 | Two MI25s |
| --- | --- | --- |
| Report | [2026-12-02-standard-1x-mi25-020c1d59](2026-12-02-standard-1x-mi25-020c1d59/) | [2026-11-25-standard-2x-mi25-84454468](2026-11-25-standard-2x-mi25-84454468/) |
| Run | `20261202T080629Z-020c1d59` | `20261125T082815Z-84454468` |
| GPUs | HIP 0 only, PCI 0000:0a:00.0 | Both cards, layer split 27 |
| KV resident | 4096 tokens (the json asked for 32768; the single-card fitter lowered it) | 32768 tokens |
| Expert cache | 4790 slots, 9.13 GiB | 6782 slots / 12.30 GiB and 5635 slots / 11.34 GiB |
| Time after load | 9 min 53 s | 8 min 59 s |
| Peak on the busy card | 77°C edge, 88°C junction, 87°C HBM | 69°C junction, 61°C HBM on the hotter card |

Medians from the engine timings. Ranges are min–max, three repeats. Short prompts are about 80 tokens, so their prompt rate is left out.

| Case | 1× prompt tok/s | 2× prompt tok/s | 1× decode tok/s | 2× decode tok/s | 1× TTFT | 2× TTFT |
| --- | --- | --- | --- | --- | --- | --- |
| short | | | 28.1 (25.8–29.6) | 32.0 (30.0–32.0) | 2.11 s | 2.29 s |
| prompt-4k | 242.1 (241.2–245.1) | 240.7 (239.8–242.9) | 25.1 (24.6–26.4) | 29.8 (28.3–33.0) | 16.96 s | 17.06 s |
| prompt-16k | 299.6 (299.5–300.9) | 355.3 (354.8–356.7) | 26.9 (25.5–27.0) | 27.8 (27.3–29.3) | 54.8 s | 46.2 s |

One card decodes at about 25–28 tok/s. Two cards decode at about 28–32 tok/s. MTP draft acceptance stayed around 60–70% on both, so that gap is the smaller expert cache and one device running every layer. Decode cache hit on the performance requests was about 81–85% on one card and about 96–98% on two.

A 4k prompt still fits the 4096-token KV window, and that prefill rate matches the two-card run. Each 16k prompt on one card logged a KV overflow and read about 1.1 GiB from RAM. The two-card run, with 32768 cells resident, read about 83 MiB, and prefill was 355 tok/s instead of 300.

An earlier two-card run the same day (`20261125T070417Z-5f930e87`, taken against an already loaded server) landed in the same band: about 240 tok/s at 4k, 356 tok/s at 16k, and 28–31 tok/s decode, also 12/12 sanity. That one is the report in the Strata benchmark PR. The folder next to this page is the later capture, because that run started the engine and kept the log, which matches how the one-card run was taken.
<img width="640" height="432" alt="chart-bar" src="https://github.com/user-attachments/assets/ac506fb1-1ee8-4a00-9999-50d9289464ba" />

