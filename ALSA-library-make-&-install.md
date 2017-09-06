**Procedure**
1. Download from ftp - ftp://ftp.alsa-project.org/pub/lib/alsa-lib-1.1.4.1.tar.bz2
2. Decompress alsa-lib-1.1.4.1.tar.bz2
3. cd <alsa-lib-1.1.4.1 location>
4. CC=<CROSS_COMPILE>-gcc ./configure --prefix=<Install_Path>  # ./configure --help to see more
5. make
6. sudo make install

**Reference**
1. http://www.linuxfromscratch.org/blfs/view/svn/multimedia/alsa-lib.html
2. http://blog.sina.com.cn/s/blog_7d7e9d0f0101lqlp.html