https://github.com/jollen/linux-alsa/wiki/Install-and-Using-Cross-Toolchain-on-Ubuntu

cat /proc/asound/modules #Check the snd card name

* Reentrant problem started from compiler

addr2line -f -e vmlinux ffff880023e8c800 #Will show the panic line (the address is r15 address)