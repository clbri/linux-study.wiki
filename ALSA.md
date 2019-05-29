# Misc
ARRAY_SIZE macro

OpenMax 把SOC接到application layer的interface

component是decoder或encoder

snd_soc_ops with CPU
snd_soc_dai_ops without CP， and include snd_soc_ops
sion
dai_link has 2 function, 
 1. CPU to CODEC
 2. CODEC to CODEC

private data put in pcm platform driver

看patch是練功最好的方法

# homework
* dapm widget & route 

# Extended studies
* Hardware
* API

# Materials

* https://www.kernel.org/doc/html/v4.10/sound/index.html
 > ALSA Soc Layer > Creating codec to codec dai link for ALSA dapm
                    ASoc Platform driver

https://github.com/jollen/linux-alsa/wiki/Install-and-Using-Cross-Toolchain-on-Ubuntu

cat /proc/asound/modules #Check the snd card name

* Reentrant problem started from compiler

addr2line -f -e vmlinux ffff880023e8c800 #Will show the panic line (the address is r15 address)

# 10 12
分頁要標成reserve page才不會被swap out, 下面幾個就是
kmalloc 
kzalloc
alloc_pages_exact(GFP_DMA | __GFP_ZERO)
get_free_pages_exact(GFP_DMA | __GFP_ZERO)

BUG_ON
3.18 之後, API 的 owner 有加上, 一般寫 driver 的人就是要正確使用 API, 但是至少用錯了有 BUG_ON 訊息。

snd_pcm_lib_get_vmalloc_page 會得到 reserved page

要馬是 DMA memory 要馬自己要 reserved page
alsa的kzalloc不一定是連續的，沒有panic是運氣好

kmalloc, kzalloc會用buddy algorithm去要連續的空間，但是要不到也有可能會不連續
alloc_pages_exact可以保證是連續的

CONFIG_KMEMCHECK=y

spinlock沒用好造成的memory leak

execute_in_process_context()

kernel panic 訊息 kworker 看到就要知道是 work queue 出問題

spin_lock_irqsave 會關閉 preemptive 跟 irq

CONFIG_KMEMLEAK=y

會偵測秀出memory 進出 function 的不對稱

preeempt_count()

要省電要用CPU governor

*PATCHES*

rename alloc_pages_exact()
* https://patchwork.kernel.org/patch/709491/

Fix spinlock usage in the trigger callback
* http://mailman.alsa-project.org/pipermail/alsa-devel/2017-February/117920.html

make new alloc_page_exact()
* https://patchwork.kernel.org/patch/698951/

# ALSA library make & install

**Procedure**
1. Download from ftp - ftp://ftp.alsa-project.org/pub/lib/alsa-lib-1.1.4.1.tar.bz2
2. Decompress alsa-lib-1.1.4.1.tar.bz2
3. cd <alsa-lib-1.1.4.1 location>
4. CC=<CROSS_COMPILE>-gcc ./configure --host=<CROSS_COMPILE>
5. make
6. sudo make DESTDIR=<install_path> install

**Reference**
1. http://www.linuxfromscratch.org/blfs/view/svn/multimedia/alsa-lib.html
2. http://blog.sina.com.cn/s/blog_7d7e9d0f0101lqlp.html