https://www.kernel.org/doc/html/v4.10/sound/index.html
 > ALSA Soc Layer > Creating codec to codec dai link for ALSA dapm
                    ASoc Platform driver

ARRAY_SIZE macro

OpenMax 把SOC接到application layer的interface

component是decoder或encoder

snd_soc_ops with CPU
snd_soc_dai_ops without CP， and include snd_soc_ops

dai_link has 2 function, 
 1. CPU to CODEC
 2. CODEC to CODEC

private data put in pcm platform driver

homework
* dapm widget & route 
