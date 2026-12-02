# MI25_Qwen3.8_Flash_Build
2x MI25, Qwen3.8 Flash Next IQ3_S build
See Strata-MI25-SETUP, I'm just a broke dude, with a couple of MI25's I flashed to WX 9100's that wanted to run some local AI models but missed the boat on cheap GPUs. I'd call anything 20-25 Tokens+ Usable for light and medium use. I consistently hit 30+ with this configuration on $160 worth of GPU's as of 11/25/2026. 

Shoutout to nerdoc & jonathanmajh for tinkering with a fork that would make this work! ref https://github.com/Niko1221/Strata/issues/4982 where I first stumbled across tinkering with it.

Same model on one of the MI25s, next to the two-card run: [bench/README.md](bench/README.md). One card still lands in the mid-20s tok/s. Two cards stay around 30.

you can force 1 as well if you want see the benchmarks, the drop isn't much, very usable.
