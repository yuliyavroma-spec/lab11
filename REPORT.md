## Laboratory work XI

Данная лабораторная работа посвещена изучению процесса создания сеансов совместной разработки с использованием инструмента **ngrok**

```sh
$ open https://ngrok.com/
```

## Tutorial

```sh
$ cd ~
$ mkdir install
$ mkdir tmp
$ export HOME_PREFIX=`pwd`/install
$ echo $HOME_PREFIX
$ export USERNAME=`whoami`
```

```sh
$ cd tmp
```

```sh
$ wget https://github.com/libevent/libevent/releases/download/release-2.1.8-stable/libevent-2.1.8-stable.tar.gz
--2026-05-20 14:16:31--  https://github.com/libevent/libevent/releases/download/release-2.1.8-stable/libevent-2.1.8-stable.tar.gz
Распознаётся github.com (github.com)… 140.82.121.4
Подключение к github.com (github.com)|140.82.121.4|:443... соединение установлено.
HTTP-запрос отправлен. Ожидание ответа… 302 Found
Адрес: https://release-assets.githubusercontent.com/github-production-release-asset/1856976/f9ea6922-e66b-11e6-9f5c-722c00daa657?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-20T11%3A56%3A09Z&rscd=attachment%3B+filename%3Dlibevent-2.1.8-stable.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-20T10%3A56%3A06Z&ske=2026-05-20T11%3A56%3A09Z&sks=b&skv=2018-11-09&sig=raoeoqzofi%2BLOUGuTw0EBA5MbXpgl2sFLNevnHSXnN8%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc3OTI3NjA5MSwibmJmIjoxNzc5Mjc1NzkxLCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.OItsvoUwkHOX3Ufj4HQGOGuvgTicNm7IoVDpWaE1kmA&response-content-disposition=attachment%3B%20filename%3Dlibevent-2.1.8-stable.tar.gz&response-content-type=application%2Foctet-stream [переход]
--2026-05-20 14:16:31--  https://release-assets.githubusercontent.com/github-production-release-asset/1856976/f9ea6922-e66b-11e6-9f5c-722c00daa657?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-20T11%3A56%3A09Z&rscd=attachment%3B+filename%3Dlibevent-2.1.8-stable.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-20T10%3A56%3A06Z&ske=2026-05-20T11%3A56%3A09Z&sks=b&skv=2018-11-09&sig=raoeoqzofi%2BLOUGuTw0EBA5MbXpgl2sFLNevnHSXnN8%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc3OTI3NjA5MSwibmJmIjoxNzc5Mjc1NzkxLCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.OItsvoUwkHOX3Ufj4HQGOGuvgTicNm7IoVDpWaE1kmA&response-content-disposition=attachment%3B%20filename%3Dlibevent-2.1.8-stable.tar.gz&response-content-type=application%2Foctet-stream
Распознаётся release-assets.githubusercontent.com (release-assets.githubusercontent.com)… 185.199.109.133, 185.199.110.133, 185.199.111.133, ...
Подключение к release-assets.githubusercontent.com (release-assets.githubusercontent.com)|185.199.109.133|:443... соединение установлено.
HTTP-запрос отправлен. Ожидание ответа… 200 OK
Длина: 1026485 (1002K) [application/octet-stream]
Сохранение в: «libevent-2.1.8-stable.tar.gz»

libevent-2.1.8-stab 100%[===================>]   1002K  2,93MB/s    за 0,3s    

2026-05-20 14:16:39 (2,93 MB/s) - «libevent-2.1.8-stable.tar.gz» сохранён [1026485/1026485]


$ tar -xvzf libevent-2.1.8-stable.tar.gz
libevent-2.1.8-stable/
libevent-2.1.8-stable/util-internal.h
libevent-2.1.8-stable/evmap.c
libevent-2.1.8-stable/epolltable-internal.h
libevent-2.1.8-stable/mm-internal.h
libevent-2.1.8-stable/libevent.pc.in
libevent-2.1.8-stable/http.c
libevent-2.1.8-stable/include/
libevent-2.1.8-stable/include/event.h
libevent-2.1.8-stable/include/evrpc.h
libevent-2.1.8-stable/include/event2/
libevent-2.1.8-stable/include/event2/tag_compat.h
libevent-2.1.8-stable/include/event2/event.h
libevent-2.1.8-stable/include/event2/rpc_struct.h
libevent-2.1.8-stable/include/event2/dns.h
libevent-2.1.8-stable/include/event2/rpc_compat.h
libevent-2.1.8-stable/include/event2/http_compat.h
libevent-2.1.8-stable/include/event2/util.h
libevent-2.1.8-stable/include/event2/event_struct.h
libevent-2.1.8-stable/include/event2/rpc.h
libevent-2.1.8-stable/include/event2/http_struct.h
libevent-2.1.8-stable/include/event2/http.h
libevent-2.1.8-stable/include/event2/tag.h
libevent-2.1.8-stable/include/event2/buffer_compat.h
libevent-2.1.8-stable/include/event2/dns_compat.h
libevent-2.1.8-stable/include/event2/bufferevent_ssl.h
libevent-2.1.8-stable/include/event2/listener.h
libevent-2.1.8-stable/include/event2/keyvalq_struct.h
libevent-2.1.8-stable/include/event2/thread.h
libevent-2.1.8-stable/include/event2/bufferevent_struct.h
libevent-2.1.8-stable/include/event2/bufferevent_compat.h
libevent-2.1.8-stable/include/event2/dns_struct.h
libevent-2.1.8-stable/include/event2/bufferevent.h
libevent-2.1.8-stable/include/event2/buffer.h
libevent-2.1.8-stable/include/event2/visibility.h
libevent-2.1.8-stable/include/event2/event_compat.h
libevent-2.1.8-stable/include/evdns.h
libevent-2.1.8-stable/include/include.am
libevent-2.1.8-stable/include/evhttp.h
libevent-2.1.8-stable/include/evutil.h
libevent-2.1.8-stable/libevent_openssl.pc.in
libevent-2.1.8-stable/m4/
libevent-2.1.8-stable/m4/acx_pthread.m4
libevent-2.1.8-stable/m4/libevent_openssl.m4
libevent-2.1.8-stable/m4/ntp_pkg_config.m4
libevent-2.1.8-stable/m4/libtool.m4
libevent-2.1.8-stable/m4/ltversion.m4
libevent-2.1.8-stable/m4/ltoptions.m4
libevent-2.1.8-stable/m4/ac_backport_259_ssizet.m4
libevent-2.1.8-stable/m4/lt~obsolete.m4
libevent-2.1.8-stable/m4/ltsugar.m4
libevent-2.1.8-stable/http-internal.h
libevent-2.1.8-stable/kqueue-internal.h
libevent-2.1.8-stable/evutil_rand.c
libevent-2.1.8-stable/iocp-internal.h
libevent-2.1.8-stable/minheap-internal.h
libevent-2.1.8-stable/evutil_time.c
libevent-2.1.8-stable/bufferevent_ratelim.c
libevent-2.1.8-stable/devpoll.c
libevent-2.1.8-stable/evconfig-private.h.in
libevent-2.1.8-stable/whatsnew-2.1.txt
libevent-2.1.8-stable/LICENSE
libevent-2.1.8-stable/evconfig-private.h
libevent-2.1.8-stable/evbuffer-internal.h
libevent-2.1.8-stable/autogen.sh
libevent-2.1.8-stable/depcomp
libevent-2.1.8-stable/ratelim-internal.h
libevent-2.1.8-stable/evthread_win32.c
libevent-2.1.8-stable/test/
libevent-2.1.8-stable/test/regress.c
libevent-2.1.8-stable/test/bench_http.c
libevent-2.1.8-stable/test/regress_et.c
libevent-2.1.8-stable/test/test-ratelim.c
libevent-2.1.8-stable/test/regress_iocp.c
libevent-2.1.8-stable/test/regress_buffer.c
libevent-2.1.8-stable/test/tinytest.h
libevent-2.1.8-stable/test/regress_zlib.c
libevent-2.1.8-stable/test/test-time.c
libevent-2.1.8-stable/test/regress_rpc.c
libevent-2.1.8-stable/test/bench.c
libevent-2.1.8-stable/test/regress_dns.c
libevent-2.1.8-stable/test/regress_thread.c
libevent-2.1.8-stable/test/regress.h
libevent-2.1.8-stable/test/regress_testutils.c
libevent-2.1.8-stable/test/test-dumpevents.c
libevent-2.1.8-stable/test/test-eof.c
libevent-2.1.8-stable/test/regress_listener.c
libevent-2.1.8-stable/test/bench_cascade.c
libevent-2.1.8-stable/test/regress.rpc
libevent-2.1.8-stable/test/test-closed.c
libevent-2.1.8-stable/test/regress_finalize.c
libevent-2.1.8-stable/test/check-dumpevents.py
libevent-2.1.8-stable/test/regress_util.c
libevent-2.1.8-stable/test/regress_ssl.c
libevent-2.1.8-stable/test/rpcgen_wrapper.sh
libevent-2.1.8-stable/test/include.am
libevent-2.1.8-stable/test/regress_minheap.c
libevent-2.1.8-stable/test/regress.gen.h
libevent-2.1.8-stable/test/Makefile.nmake
libevent-2.1.8-stable/test/tinytest_macros.h
libevent-2.1.8-stable/test/regress_testutils.h
libevent-2.1.8-stable/test/bench_httpclient.c
libevent-2.1.8-stable/test/regress_http.c
libevent-2.1.8-stable/test/tinytest_local.h
libevent-2.1.8-stable/test/test-init.c
libevent-2.1.8-stable/test/regress_bufferevent.c
libevent-2.1.8-stable/test/regress_main.c
libevent-2.1.8-stable/test/regress.gen.c
libevent-2.1.8-stable/test/test-fdleak.c
libevent-2.1.8-stable/test/tinytest.c
libevent-2.1.8-stable/test/test-changelist.c
libevent-2.1.8-stable/test/test.sh
libevent-2.1.8-stable/test/regress_thread.h
libevent-2.1.8-stable/test/test-weof.c
libevent-2.1.8-stable/event_tagging.c
libevent-2.1.8-stable/configure
libevent-2.1.8-stable/log-internal.h
libevent-2.1.8-stable/WIN32-Code/
libevent-2.1.8-stable/WIN32-Code/nmake/
libevent-2.1.8-stable/WIN32-Code/nmake/evconfig-private.h
libevent-2.1.8-stable/WIN32-Code/nmake/event2/
libevent-2.1.8-stable/WIN32-Code/nmake/event2/event-config.h
libevent-2.1.8-stable/WIN32-Code/tree.h
libevent-2.1.8-stable/ht-internal.h
libevent-2.1.8-stable/configure.ac
libevent-2.1.8-stable/buffer_iocp.c
libevent-2.1.8-stable/bufferevent_async.c
libevent-2.1.8-stable/config.h.in
libevent-2.1.8-stable/libevent_core.pc.in
libevent-2.1.8-stable/Makefile.am
libevent-2.1.8-stable/time-internal.h
libevent-2.1.8-stable/evthread_pthread.c
libevent-2.1.8-stable/epoll_sub.c
libevent-2.1.8-stable/ChangeLog-1.4
libevent-2.1.8-stable/log.c
libevent-2.1.8-stable/poll.c
libevent-2.1.8-stable/make-event-config.sed
libevent-2.1.8-stable/evmap-internal.h
libevent-2.1.8-stable/aclocal.m4
libevent-2.1.8-stable/changelist-internal.h
libevent-2.1.8-stable/listener.c
libevent-2.1.8-stable/config.sub
libevent-2.1.8-stable/missing
libevent-2.1.8-stable/bufferevent_filter.c
libevent-2.1.8-stable/ipv6-internal.h
libevent-2.1.8-stable/ltmain.sh
libevent-2.1.8-stable/install-sh
libevent-2.1.8-stable/evsignal-internal.h
libevent-2.1.8-stable/buffer.c
libevent-2.1.8-stable/compile
libevent-2.1.8-stable/bufferevent_pair.c
libevent-2.1.8-stable/select.c
libevent-2.1.8-stable/bufferevent-internal.h
libevent-2.1.8-stable/evrpc-internal.h
libevent-2.1.8-stable/whatsnew-2.0.txt
libevent-2.1.8-stable/test-driver
libevent-2.1.8-stable/evutil.c
libevent-2.1.8-stable/ChangeLog-2.0
libevent-2.1.8-stable/signal.c
libevent-2.1.8-stable/sample/
libevent-2.1.8-stable/sample/signal-test.c
libevent-2.1.8-stable/sample/hostcheck.h
libevent-2.1.8-stable/sample/le-proxy.c
libevent-2.1.8-stable/sample/openssl_hostname_validation.c
libevent-2.1.8-stable/sample/http-server.c
libevent-2.1.8-stable/sample/time-test.c
libevent-2.1.8-stable/sample/event-read-fifo.c
libevent-2.1.8-stable/sample/http-connect.c
libevent-2.1.8-stable/sample/https-client.c
libevent-2.1.8-stable/sample/hello-world.c
libevent-2.1.8-stable/sample/include.am
libevent-2.1.8-stable/sample/dns-example.c
libevent-2.1.8-stable/sample/openssl_hostname_validation.h
libevent-2.1.8-stable/sample/hostcheck.c
libevent-2.1.8-stable/bufferevent.c
libevent-2.1.8-stable/bufferevent_sock.c
libevent-2.1.8-stable/Makefile.nmake
libevent-2.1.8-stable/event_rpcgen.py
libevent-2.1.8-stable/libevent_extra.pc.in
libevent-2.1.8-stable/ChangeLog
libevent-2.1.8-stable/evthread.c
libevent-2.1.8-stable/win32select.c
libevent-2.1.8-stable/config.guess
libevent-2.1.8-stable/arc4random.c
libevent-2.1.8-stable/evthread-internal.h
libevent-2.1.8-stable/bufferevent_openssl.c
libevent-2.1.8-stable/kqueue.c
libevent-2.1.8-stable/event_iocp.c
libevent-2.1.8-stable/Doxyfile
libevent-2.1.8-stable/defer-internal.h
libevent-2.1.8-stable/epoll.c
libevent-2.1.8-stable/strlcpy-internal.h
libevent-2.1.8-stable/event.c
libevent-2.1.8-stable/Makefile.in
libevent-2.1.8-stable/evport.c
libevent-2.1.8-stable/strlcpy.c
libevent-2.1.8-stable/evdns.c
libevent-2.1.8-stable/evrpc.c
libevent-2.1.8-stable/event-internal.h
libevent-2.1.8-stable/openssl-compat.h
libevent-2.1.8-stable/compat/
libevent-2.1.8-stable/compat/sys/
libevent-2.1.8-stable/compat/sys/queue.h
libevent-2.1.8-stable/libevent_pthreads.pc.in

$ cd libevent-2.1.8-stable
$ ./configure --prefix=${HOME_PREFIX}
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking whether make supports nested variables... (cached) yes
checking for style of include used by make... GNU
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables... 
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking whether gcc understands -c and -o together... yes
checking dependency style of gcc... gcc3
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /usr/bin/grep
checking for egrep... /usr/bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking minix/config.h usability... no
checking minix/config.h presence... no
checking for minix/config.h... no
checking whether it is safe to define __EXTENSIONS__... yes
checking build system type... x86_64-unknown-linux-gnu
checking host system type... x86_64-unknown-linux-gnu
checking whether ln -s works... yes
checking for a sed that does not truncate output... /usr/bin/sed
checking whether gcc needs -traditional... no
checking how to print strings... printf
checking for a sed that does not truncate output... (cached) /usr/bin/sed
checking for fgrep... /usr/bin/grep -F
checking for ld used by gcc... /usr/bin/ld
checking if the linker (/usr/bin/ld) is GNU ld... yes
checking for BSD- or MS-compatible name lister (nm)... /usr/bin/nm -B
checking the name lister (/usr/bin/nm -B) interface... BSD nm
checking the maximum length of command line arguments... 1572864
checking how to convert x86_64-unknown-linux-gnu file names to x86_64-unknown-linux-gnu format... func_convert_file_noop
checking how to convert x86_64-unknown-linux-gnu file names to toolchain format... func_convert_file_noop
checking for /usr/bin/ld option to reload object files... -r
checking for objdump... objdump
checking how to recognize dependent libraries... pass_all
checking for dlltool... no
checking how to associate runtime and link libraries... printf %s\n
checking for ar... ar
checking for archiver @FILE support... @
checking for strip... strip
checking for ranlib... ranlib
checking command to parse /usr/bin/nm -B output from gcc object... ok
checking for sysroot... no
checking for a working dd... /usr/bin/dd
checking how to truncate binary pipes... /usr/bin/dd bs=4096 count=1
checking for mt... mt
checking if mt is a manifest tool... no
checking for dlfcn.h... yes
checking for objdir... .libs
checking if gcc supports -fno-rtti -fno-exceptions... no
checking for gcc option to produce PIC... -fPIC -DPIC
checking if gcc PIC flag -fPIC -DPIC works... yes
checking if gcc static flag -static works... yes
checking if gcc supports -c -o file.o... yes
checking if gcc supports -c -o file.o... (cached) yes
checking whether the gcc linker (/usr/bin/ld -m elf_x86_64) supports shared libraries... yes
checking whether -lc should be explicitly linked in... no
checking dynamic linker characteristics... GNU/Linux ld.so
checking how to hardcode library paths into programs... immediate
checking whether stripping libraries is possible... yes
checking if libtool supports shared libraries... yes
checking whether to build shared libraries... yes
checking whether to build static libraries... yes
checking for library containing inet_ntoa... none required
checking for library containing socket... none required
checking for library containing inet_aton... none required
checking for library containing clock_gettime... none required
checking for clock_gettime... yes
checking for library containing sendfile... none required
checking for WIN32... no
checking for CYGWIN... no
checking zlib.h usability... no
checking zlib.h presence... no
checking for zlib.h... no
checking for special C compiler options needed for large files... no
checking for _FILE_OFFSET_BITS value needed for large files... no
checking for pkg-config... /usr/bin/pkg-config
checking if pkg-config is at least version 0.15.0... yes
checking for library containing SSL_new... no
checking for library containing SSL_new... no
checking arpa/inet.h usability... yes
checking arpa/inet.h presence... yes
checking for arpa/inet.h... yes
checking fcntl.h usability... yes
checking fcntl.h presence... yes
checking for fcntl.h... yes
checking ifaddrs.h usability... yes
checking ifaddrs.h presence... yes
checking for ifaddrs.h... yes
checking mach/mach_time.h usability... no
checking mach/mach_time.h presence... no
checking for mach/mach_time.h... no
checking netdb.h usability... yes
checking netdb.h presence... yes
checking for netdb.h... yes
checking netinet/in.h usability... yes
checking netinet/in.h presence... yes
checking for netinet/in.h... yes
checking netinet/in6.h usability... no
checking netinet/in6.h presence... no
checking for netinet/in6.h... no
checking netinet/tcp.h usability... yes
checking netinet/tcp.h presence... yes
checking for netinet/tcp.h... yes
checking poll.h usability... yes
checking poll.h presence... yes
checking for poll.h... yes
checking port.h usability... no
checking port.h presence... no
checking for port.h... no
checking stdarg.h usability... yes
checking stdarg.h presence... yes
checking for stdarg.h... yes
checking stddef.h usability... yes
checking stddef.h presence... yes
checking for stddef.h... yes
checking sys/devpoll.h usability... no
checking sys/devpoll.h presence... no
checking for sys/devpoll.h... no
checking sys/epoll.h usability... yes
checking sys/epoll.h presence... yes
checking for sys/epoll.h... yes
checking sys/event.h usability... no
checking sys/event.h presence... no
checking for sys/event.h... no
checking sys/eventfd.h usability... yes
checking sys/eventfd.h presence... yes
checking for sys/eventfd.h... yes
checking sys/ioctl.h usability... yes
checking sys/ioctl.h presence... yes
checking for sys/ioctl.h... yes
checking sys/mman.h usability... yes
checking sys/mman.h presence... yes
checking for sys/mman.h... yes
checking sys/param.h usability... yes
checking sys/param.h presence... yes
checking for sys/param.h... yes
checking sys/queue.h usability... yes
checking sys/queue.h presence... yes
checking for sys/queue.h... yes
checking sys/resource.h usability... yes
checking sys/resource.h presence... yes
checking for sys/resource.h... yes
checking sys/select.h usability... yes
checking sys/select.h presence... yes
checking for sys/select.h... yes
checking sys/sendfile.h usability... yes
checking sys/sendfile.h presence... yes
checking for sys/sendfile.h... yes
checking sys/socket.h usability... yes
checking sys/socket.h presence... yes
checking for sys/socket.h... yes
checking for sys/stat.h... (cached) yes
checking sys/time.h usability... yes
checking sys/time.h presence... yes
checking for sys/time.h... yes
checking sys/timerfd.h usability... yes
checking sys/timerfd.h presence... yes
checking for sys/timerfd.h... yes
checking sys/uio.h usability... yes
checking sys/uio.h presence... yes
checking for sys/uio.h... yes
checking sys/wait.h usability... yes
checking sys/wait.h presence... yes
checking for sys/wait.h... yes
checking errno.h usability... yes
checking errno.h presence... yes
checking for errno.h... yes
checking for sys/sysctl.h... no
checking for TAILQ_FOREACH in sys/queue.h... yes
checking for timeradd in sys/time.h... yes
checking for timercmp in sys/time.h... yes
checking for timerclear in sys/time.h... yes
checking for timerisset in sys/time.h... yes
checking for an ANSI C-conforming const... yes
checking for inline... inline
checking whether time.h and sys/time.h may both be included... yes
checking for accept4... yes
checking for arc4random... yes
checking for arc4random_buf... yes
checking for eventfd... yes
checking for epoll_create1... yes
checking for fcntl... yes
checking for getegid... yes
checking for geteuid... yes
checking for getifaddrs... yes
checking for getnameinfo... yes
checking for getprotobynumber... yes
checking for gettimeofday... yes
checking for inet_ntop... yes
checking for inet_pton... yes
checking for issetugid... no
checking for mach_absolute_time... no
checking for mmap... yes
checking for nanosleep... yes
checking for pipe... yes
checking for pipe2... yes
checking for putenv... yes
checking for sendfile... yes
checking for setenv... yes
checking for setrlimit... yes
checking for sigaction... yes
checking for signal... yes
checking for splice... yes
checking for strlcpy... yes
checking for strsep... yes
checking for strtok_r... yes
checking for strtoll... yes
checking for sysctl... no
checking for timerfd_create... yes
checking for umask... yes
checking for unsetenv... yes
checking for usleep... yes
checking for vasprintf... yes
checking for getservbyname... yes
checking for getaddrinfo... yes
checking for F_SETFD in fcntl.h... yes
checking for select... yes
checking for poll... yes
checking for epoll_ctl... yes
checking waitpid support WNOWAIT... no
checking for port_create... no
checking for pid_t... yes
checking for size_t... yes
checking for ssize_t... yes
checking for uint64_t... yes
checking for uint32_t... yes
checking for uint16_t... yes
checking for uint8_t... yes
checking for uintptr_t... yes
checking for fd_mask... yes
checking size of long long... 8
checking size of long... 8
checking size of int... 4
checking size of short... 2
checking size of size_t... 8
checking size of void *... 8
checking size of off_t... 8
checking for struct in6_addr... yes
checking for struct sockaddr_in6... yes
checking for sa_family_t... yes
checking for struct addrinfo... yes
checking for struct sockaddr_storage... yes
checking for struct in6_addr.s6_addr32... yes
checking for struct in6_addr.s6_addr16... yes
checking for struct sockaddr_in.sin_len... no
checking for struct sockaddr_in6.sin6_len... no
checking for struct sockaddr_storage.ss_family... yes
checking for struct sockaddr_storage.__ss_family... no
checking for struct so_linger... no
checking for socklen_t... yes
checking whether our compiler supports __func__... yes
checking for the pthreads library -lpthreads... no
checking whether pthreads work without any flags... yes
checking for joinable pthread attribute... PTHREAD_CREATE_JOINABLE
checking if more special flags are required for pthreads... no
checking size of pthread_t... 8
checking for library containing ERR_remove_thread_state... no
checking that generated files are newer than configure... done
configure: creating ./config.status
config.status: creating libevent.pc
config.status: creating libevent_openssl.pc
config.status: creating libevent_pthreads.pc
config.status: creating libevent_core.pc
config.status: creating libevent_extra.pc
config.status: creating Makefile
config.status: creating config.h
config.status: creating evconfig-private.h
config.status: evconfig-private.h is unchanged
config.status: executing depfiles commands
config.status: executing libtool commands

$ make && make install
make  all-am
make[1]: вход в каталог «/home/yulia/tmp/libevent-2.1.8-stable»
  CC       evutil_rand.lo

$ cd ..
```

```sh
$ wget http://invisible-island.net/datafiles/release/ncurses.tar.gz
$ tar -xvzf ncurses.tar.gz
ncurses-6.6/menu/m_item_val.c
ncurses-6.6/menu/m_userptr.c
ncurses-6.6/menu/m_driver.c
ncurses-6.6/menu/llib-lmenu
ncurses-6.6/menu/m_trace.c
ncurses-6.6/menu/m_post.c
ncurses-6.6/menu/m_item_top.c
ncurses-6.6/menu/m_scale.c
ncurses-6.6/menu/modules
ncurses-6.6/menu/m_win.c
ncurses-6.6/menu/Makefile.in
ncurses-6.6/menu/m_items.c
ncurses-6.6/menu/m_item_opt.c
ncurses-6.6/menu/menu.priv.h
ncurses-6.6/menu/m_item_new.c
ncurses-6.6/man/curs_kernel.3x
ncurses-6.6/man/curs_clear.3x
ncurses-6.6/man/curs_addwstr.3x
ncurses-6.6/man/curs_add_wch.3x
ncurses-6.6/man/curs_scroll.3x
ncurses-6.6/man/curs_touch.3x
ncurses-6.6/man/terminfo.head
ncurses-6.6/man/form_field_new.3x
ncurses-6.6/man/curs_in_wch.3x
ncurses-6.6/man/curs_inwstr.3x
ncurses-6.6/man/curs_add_wchstr.3x
ncurses-6.6/man/curs_addchstr.3x
ncurses-6.6/man/curs_inch.3x
ncurses-6.6/man/form.3x
ncurses-6.6/man/menu_userptr.3x
ncurses-6.6/man/curs_attr.3x
ncurses-6.6/man/form_new_page.3x
ncurses-6.6/man/curs_initscr.3x
ncurses-6.6/man/curs_variables.3x
ncurses-6.6/man/term.7
ncurses-6.6/man/form_opts.3x
ncurses-6.6/man/mitem_new.3x
ncurses-6.6/man/curs_color.3x
ncurses-6.6/man/form_field_buffer.3x
ncurses-6.6/man/curs_pad.3x
ncurses-6.6/man/default_colors.3x
ncurses-6.6/man/manlinks.sed
ncurses-6.6/man/form_cursor.3x
ncurses-6.6/man/mitem_opts.3x
ncurses-6.6/man/term_variables.3x
ncurses-6.6/man/curs_ins_wstr.3x
ncurses-6.6/man/curs_sp_funcs.3x
ncurses-6.6/man/menu_requestname.3x
ncurses-6.6/man/curs_terminfo.3x
ncurses-6.6/man/mitem_userptr.3x
ncurses-6.6/man/curs_outopts.3x
ncurses-6.6/man/captoinfo.1m
ncurses-6.6/man/curs_in_wchstr.3x
ncurses-6.6/man/curs_memleaks.3x
ncurses-6.6/man/ncurses.3x
ncurses-6.6/man/curs_get_wstr.3x
ncurses-6.6/man/menu_driver.3x
ncurses-6.6/man/tabs.1
ncurses-6.6/man/curs_deleteln.3x
ncurses-6.6/man/menu_mark.3x
ncurses-6.6/man/menu_pattern.3x
ncurses-6.6/man/form_field_just.3x
ncurses-6.6/man/menu_new.3x
ncurses-6.6/man/menu_spacing.3x
ncurses-6.6/man/form_field.3x
ncurses-6.6/man/form_post.3x
ncurses-6.6/man/Makefile.in
ncurses-6.6/man/MKncu_config.in
ncurses-6.6/man/menu_hook.3x
ncurses-6.6/man/curs_getcchar.3x
ncurses-6.6/man/curs_addstr.3x
ncurses-6.6/man/curs_opaque.3x
ncurses-6.6/man/curs_refresh.3x
ncurses-6.6/man/menu_win.3x
ncurses-6.6/man/curs_insch.3x
ncurses-6.6/man/menu_format.3x
ncurses-6.6/man/curs_termcap.3x
ncurses-6.6/man/form_requestname.3x
ncurses-6.6/man/curs_instr.3x
ncurses-6.6/man/mitem_value.3x
ncurses-6.6/man/form_field_info.3x
ncurses-6.6/man/tput.1
ncurses-6.6/man/curs_move.3x
ncurses-6.6/man/curs_extend.3x
ncurses-6.6/man/man_db.renames.in
ncurses-6.6/man/curs_legacy.3x
ncurses-6.6/man/curs_delch.3x
ncurses-6.6/man/curs_trace.3x
ncurses-6.6/man/curs_scr_dump.3x
ncurses-6.6/man/manhtml.aliases
ncurses-6.6/man/curs_beep.3x
ncurses-6.6/man/form_data.3x
ncurses-6.6/man/resizeterm.3x
ncurses-6.6/man/form_variables.3x
ncurses-6.6/man/infotocap.1m
ncurses-6.6/man/curs_bkgrnd.3x
ncurses-6.6/man/curs_insstr.3x
ncurses-6.6/man/mitem_name.3x
ncurses-6.6/man/clear.1
ncurses-6.6/man/curs_print.3x
ncurses-6.6/man/curs_border_set.3x
ncurses-6.6/man/MKterminfo.sh
ncurses-6.6/man/curs_util.3x
ncurses-6.6/man/curs_inchstr.3x
ncurses-6.6/man/menu.3x
ncurses-6.6/man/menu_post.3x
ncurses-6.6/man/form_new.3x
ncurses-6.6/man/form_page.3x
ncurses-6.6/man/infocmp.1m
ncurses-6.6/man/manhtml.externs
ncurses-6.6/man/wresize.3x
ncurses-6.6/man/curs_inopts.3x
ncurses-6.6/man/curs_get_wch.3x
ncurses-6.6/man/curs_printw.3x
ncurses-6.6/man/legacy_coding.3x
ncurses-6.6/man/form_win.3x
ncurses-6.6/man/define_key.3x
ncurses-6.6/man/form_field_userptr.3x
ncurses-6.6/man/menu_items.3x
ncurses-6.6/man/user_caps.5
ncurses-6.6/man/form_hook.3x
ncurses-6.6/man/MKada_config.in
ncurses-6.6/man/menu_cursor.3x
ncurses-6.6/man/tset.1
ncurses-6.6/man/terminfo.tail
ncurses-6.6/man/form_userptr.3x
ncurses-6.6/man/mitem_visible.3x
ncurses-6.6/man/curs_termattrs.3x
ncurses-6.6/man/make_sed.sh
ncurses-6.6/man/curs_mouse.3x
ncurses-6.6/man/menu_opts.3x
ncurses-6.6/man/form_field_validation.3x
ncurses-6.6/man/new_pair.3x
ncurses-6.6/man/form_fieldtype.3x
ncurses-6.6/man/form_field_opts.3x
ncurses-6.6/man/curs_window.3x
ncurses-6.6/man/form_driver.3x
ncurses-6.6/man/term.5
ncurses-6.6/man/curs_getstr.3x
ncurses-6.6/man/curs_border.3x
ncurses-6.6/man/curs_slk.3x
ncurses-6.6/man/curs_threads.3x
ncurses-6.6/man/mitem_current.3x
ncurses-6.6/man/form_field_attributes.3x
ncurses-6.6/man/tic.1m
ncurses-6.6/man/curs_addch.3x
ncurses-6.6/man/scr_dump.5
ncurses-6.6/man/curs_scanw.3x
ncurses-6.6/man/key_defined.3x
ncurses-6.6/man/keyok.3x
ncurses-6.6/man/menu_attributes.3x
ncurses-6.6/man/panel.3x
ncurses-6.6/man/curs_overlay.3x
ncurses-6.6/man/toe.1m
ncurses-6.6/man/keybound.3x
ncurses-6.6/man/curs_getyx.3x
ncurses-6.6/man/curs_ins_wch.3x
ncurses-6.6/man/curs_getch.3x
ncurses-6.6/man/curs_bkgd.3x
ncurses-6.6/include/ncurses_cfg.hin
ncurses-6.6/include/nc_string.h
ncurses-6.6/include/MKkey_defs.sh
ncurses-6.6/include/tic.h
ncurses-6.6/include/capdefaults.c
ncurses-6.6/include/nc_win32.h.in
ncurses-6.6/include/curses.tail
ncurses-6.6/include/MKterm.h.awk.in
ncurses-6.6/include/hashed_db.h
ncurses-6.6/include/ncurses_defs
ncurses-6.6/include/Caps-ncurses
ncurses-6.6/include/nc_termios.h
ncurses-6.6/include/nc_tparm.h
ncurses-6.6/include/nc_access.h
ncurses-6.6/include/headers
ncurses-6.6/include/Caps.hpux11
ncurses-6.6/include/ncurses_dll.h.in
ncurses-6.6/include/MKhashsize.sh
ncurses-6.6/include/Caps.osf1r5
ncurses-6.6/include/Caps.uwin
ncurses-6.6/include/curses.wide
ncurses-6.6/include/nc_panel.h
ncurses-6.6/include/curses.h.in
ncurses-6.6/include/Makefile.in
ncurses-6.6/include/Caps.keys
ncurses-6.6/include/MKncurses_def.sh
ncurses-6.6/include/term_entry.h
ncurses-6.6/include/edit_cfg.sh
ncurses-6.6/include/termcap.h.in
ncurses-6.6/include/MKparametrized.sh
ncurses-6.6/include/curses.events
ncurses-6.6/include/unctrl.h.in
ncurses-6.6/include/Caps
ncurses-6.6/include/Caps.aix4
ncurses-6.6/include/nc_alloc.h
ncurses-6.6/package/mingw-ncurses.nsi
ncurses-6.6/package/ncursesw.map
ncurses-6.6/package/debian/
ncurses-6.6/package/debian-mingw64/
ncurses-6.6/package/ncursesw.sym
ncurses-6.6/package/ncurses.spec
ncurses-6.6/package/ncurses.map
ncurses-6.6/package/ncursestw.map
ncurses-6.6/package/ncursest.sym
ncurses-6.6/package/debian-mingw/
ncurses-6.6/package/ncurses.sym
ncurses-6.6/package/mingw-ncurses.spec
ncurses-6.6/package/ncursest.map
ncurses-6.6/package/ncursestw.sym
ncurses-6.6/package/ncursest.spec
ncurses-6.6/package/debian-mingw/changelog
ncurses-6.6/package/debian-mingw/watch
ncurses-6.6/package/debian-mingw/compat
ncurses-6.6/package/debian-mingw/copyright
ncurses-6.6/package/debian-mingw/control
ncurses-6.6/package/debian-mingw/source/
ncurses-6.6/package/debian-mingw/rules
ncurses-6.6/package/debian-mingw/mingw32-ncurses6td.lintian-overrides
ncurses-6.6/package/debian-mingw/source/format
ncurses-6.6/package/debian-mingw64/control
ncurses-6.6/package/debian-mingw64/rules
ncurses-6.6/package/debian-mingw64/source/
ncurses-6.6/package/debian-mingw64/compat
ncurses-6.6/package/debian-mingw64/mingw64-ncurses6td.lintian-overrides
ncurses-6.6/package/debian-mingw64/changelog
ncurses-6.6/package/debian-mingw64/watch
ncurses-6.6/package/debian-mingw64/copyright
ncurses-6.6/package/debian-mingw64/source/format
ncurses-6.6/package/debian/ncurses6td.lintian-overrides
ncurses-6.6/package/debian/compat
ncurses-6.6/package/debian/rules
ncurses-6.6/package/debian/copyright
ncurses-6.6/package/debian/ncurses6td.triggers
ncurses-6.6/package/debian/control
ncurses-6.6/package/debian/ncursest6td.triggers
ncurses-6.6/package/debian/source/
ncurses-6.6/package/debian/ncursest6td.lintian-overrides
ncurses-6.6/package/debian/changelog
ncurses-6.6/package/debian/watch
ncurses-6.6/package/debian/source/format
ncurses-6.6/misc/magic
ncurses-6.6/misc/emx.src
ncurses-6.6/misc/ncurses.supp
ncurses-6.6/misc/ncurses-config.in
ncurses-6.6/misc/Makefile.in
ncurses-6.6/misc/ncurses.def
ncurses-6.6/misc/cmpdef.cmd
ncurses-6.6/misc/terminfo.src
ncurses-6.6/misc/makedef.cmd
ncurses-6.6/misc/ncurses.ref
ncurses-6.6/misc/gen_edit.sh
ncurses-6.6/misc/form.ref
ncurses-6.6/misc/tdlint
ncurses-6.6/misc/run_tic.in
ncurses-6.6/misc/csort
ncurses-6.6/misc/cleantic.cmd
ncurses-6.6/misc/tabset/
ncurses-6.6/misc/menu.ref
ncurses-6.6/misc/panel.ref
ncurses-6.6/misc/shlib
ncurses-6.6/misc/form.def
ncurses-6.6/misc/panel.def
ncurses-6.6/misc/menu.def
ncurses-6.6/misc/chkdef.cmd
ncurses-6.6/misc/ncu2openbsd
ncurses-6.6/misc/makellib
ncurses-6.6/misc/gen-pkgconfig.in
ncurses-6.6/misc/tabset/std
ncurses-6.6/misc/tabset/vt300
ncurses-6.6/misc/tabset/stdcrt
ncurses-6.6/misc/tabset/vt100
ncurses-6.6/progs/infocmp.c
ncurses-6.6/progs/clear_cmd.h
ncurses-6.6/progs/tty_settings.c
ncurses-6.6/progs/tset.c
ncurses-6.6/progs/reset_cmd.c
ncurses-6.6/progs/dump_entry.c
ncurses-6.6/progs/toe.c
ncurses-6.6/progs/Makefile.in
ncurses-6.6/progs/MKtermsort.sh
ncurses-6.6/progs/clear.c
ncurses-6.6/progs/progs.priv.h
ncurses-6.6/progs/tparm_type.c
ncurses-6.6/progs/reset_cmd.h
ncurses-6.6/progs/tput.c
ncurses-6.6/progs/dump_entry.h
ncurses-6.6/progs/clear_cmd.c
ncurses-6.6/progs/tty_settings.h
ncurses-6.6/progs/transform.c
ncurses-6.6/progs/capconvert
ncurses-6.6/progs/modules
ncurses-6.6/progs/tparm_type.h
ncurses-6.6/progs/tic.c
ncurses-6.6/progs/clear.sh
ncurses-6.6/progs/tabs.c
ncurses-6.6/form/form.priv.h
ncurses-6.6/form/frm_hook.c
ncurses-6.6/form/fld_type.c
ncurses-6.6/form/llib-lformw
ncurses-6.6/form/fty_generic.c
ncurses-6.6/form/fld_ftlink.c
ncurses-6.6/form/fty_enum.c
ncurses-6.6/form/modules
ncurses-6.6/form/frm_req_name.c
ncurses-6.6/form/fld_def.c
ncurses-6.6/form/fty_num.c
ncurses-6.6/form/fty_int.c
ncurses-6.6/form/fty_alnum.c
ncurses-6.6/form/fld_dup.c
ncurses-6.6/form/llib-lform
ncurses-6.6/form/frm_user.c
ncurses-6.6/form/fld_ftchoice.c
ncurses-6.6/form/llib-lformt
ncurses-6.6/form/frm_win.c
ncurses-6.6/form/frm_page.c
ncurses-6.6/form/fld_pad.c
ncurses-6.6/form/frm_opts.c
ncurses-6.6/form/fld_max.c
ncurses-6.6/form/fty_ipv4.c
ncurses-6.6/form/f_trace.c
ncurses-6.6/form/frm_cursor.c
ncurses-6.6/form/form.h
ncurses-6.6/form/frm_scale.c
ncurses-6.6/form/llib-lformtw
ncurses-6.6/form/frm_driver.c
ncurses-6.6/form/fld_info.c
ncurses-6.6/form/frm_data.c
ncurses-6.6/form/fld_move.c
ncurses-6.6/form/fld_arg.c
ncurses-6.6/form/frm_post.c
ncurses-6.6/form/fld_just.c
ncurses-6.6/form/fld_newftyp.c
ncurses-6.6/form/frm_sub.c
ncurses-6.6/form/fld_attr.c
ncurses-6.6/form/fld_link.c
ncurses-6.6/form/headers
ncurses-6.6/form/fty_alpha.c
ncurses-6.6/form/fty_regex.c
ncurses-6.6/form/fld_user.c
ncurses-6.6/form/READ.ME
ncurses-6.6/form/Makefile.in
ncurses-6.6/form/frm_def.c
ncurses-6.6/form/fld_page.c
ncurses-6.6/form/fld_opts.c
ncurses-6.6/form/fld_current.c
ncurses-6.6/form/fld_stat.c
ncurses-6.6/test/dots_termcap.c
ncurses-6.6/test/worm.c
ncurses-6.6/test/test_sgr.c
ncurses-6.6/test/lrtest.c
ncurses-6.6/test/test_addstr.c
ncurses-6.6/test/Makefile.in
ncurses-6.6/test/testaddch.c
ncurses-6.6/test/firstlast.c
ncurses-6.6/test/move_field.c
ncurses-6.6/test/test_getstr.c
ncurses-6.6/test/keynames.c
ncurses-6.6/test/knight.c
ncurses-6.6/test/mensetmanus.xbm
ncurses-6.6/test/programs
ncurses-6.6/test/dup_field.c
ncurses-6.6/test/README
ncurses-6.6/test/picsmap.h
ncurses-6.6/test/widechars-utf8.txt
ncurses-6.6/test/popup_msg.h
ncurses-6.6/test/xterm-color_48x48.xpm
ncurses-6.6/test/color_content.c
ncurses-6.6/test/extended_color.c
ncurses-6.6/test/package/
ncurses-6.6/test/key_names.c
ncurses-6.6/test/bs.6
ncurses-6.6/test/dots_curses.c
ncurses-6.6/test/test.priv.h
ncurses-6.6/test/testscanw.c
ncurses-6.6/test/demo_new_pair.c
ncurses-6.6/test/demo_altkeys.c
ncurses-6.6/test/demo_defkey.c
ncurses-6.6/test/ncurses.c
ncurses-6.6/test/gdc.c
ncurses-6.6/test/test_mouse.c
ncurses-6.6/test/linedata.h
ncurses-6.6/test/test_setupterm.c
ncurses-6.6/test/sp_tinfo.c
ncurses-6.6/test/dump_window.h
ncurses-6.6/test/inchs.c
ncurses-6.6/test/test_opaque.c
ncurses-6.6/test/demo_forms.c
ncurses-6.6/test/background.c
ncurses-6.6/test/hashtest.c
ncurses-6.6/test/tclock.c
ncurses-6.6/test/configure.in
ncurses-6.6/test/savescreen.c
ncurses-6.6/test/modules
ncurses-6.6/test/make-tar.sh
ncurses-6.6/test/tracemunch
ncurses-6.6/test/widechars-utf8-tabs.txt
ncurses-6.6/test/test_add_wchstr.c
ncurses-6.6/test/combine.c
ncurses-6.6/test/cardfile.c
ncurses-6.6/test/linux-color.dat
ncurses-6.6/test/test_arrays.c
ncurses-6.6/test/edit_field.h
ncurses-6.6/test/demo_forms.txt
ncurses-6.6/test/xmas.c
ncurses-6.6/test/color_set.c
ncurses-6.6/test/movewindow.c
ncurses-6.6/test/terminal.xbm
ncurses-6.6/test/railroad.c
ncurses-6.6/test/testcurs.c
ncurses-6.6/test/dots.c
ncurses-6.6/test/test_tparm.c
ncurses-6.6/test/test_unget_wch.c
ncurses-6.6/test/tput-colorcube
ncurses-6.6/test/test_vidputs.c
ncurses-6.6/test/pair_content.c
ncurses-6.6/test/ins_wide.c
ncurses-6.6/test/hanoi.c
ncurses-6.6/test/picsmap.c
ncurses-6.6/test/form_driver_w.c
ncurses-6.6/test/popup_msg.c
ncurses-6.6/test/aclocal.m4
ncurses-6.6/test/gdc.6
ncurses-6.6/test/test_vid_puts.c
ncurses-6.6/test/test_inwstr.c
ncurses-6.6/test/bulgarian-utf8.txt
ncurses-6.6/test/insdelln.c
ncurses-6.6/test/demo_keyok.c
ncurses-6.6/test/firework.c
ncurses-6.6/test/listused.sh
ncurses-6.6/test/test_addchstr.c
ncurses-6.6/test/tput-initc
ncurses-6.6/test/padview.c
ncurses-6.6/test/dots_mvcur.c
ncurses-6.6/test/rain.c
ncurses-6.6/test/newdemo.c
ncurses-6.6/test/clip_printw.c
ncurses-6.6/test/edit_field.c
ncurses-6.6/test/configure
ncurses-6.6/test/filter.c
ncurses-6.6/test/test_instr.c
ncurses-6.6/test/mk-test.awk
ncurses-6.6/test/mini.xterm_48x48.xpm
ncurses-6.6/test/demo_termcap.c
ncurses-6.6/test/inserts.c
ncurses-6.6/test/xterm-88color.dat
ncurses-6.6/test/back_ground.c
ncurses-6.6/test/dots_xcurses.c
ncurses-6.6/test/inch_wide.c
ncurses-6.6/test/savescreen.sh
ncurses-6.6/test/xterm-16color.dat
ncurses-6.6/test/ncurses_tst.hin
ncurses-6.6/test/escherknot.xbm
ncurses-6.6/test/dump_window.c
ncurses-6.6/test/demo_panels.c
ncurses-6.6/test/view.c
ncurses-6.6/test/test_get_wstr.c
ncurses-6.6/test/list_keys.c
ncurses-6.6/test/demo_menus.c
ncurses-6.6/test/test_endwin.c
ncurses-6.6/test/chgat.c
ncurses-6.6/test/redraw.c
ncurses-6.6/test/parse_rgb.h
ncurses-6.6/test/foldkeys.c
ncurses-6.6/test/echochar.c
ncurses-6.6/test/bs.c
ncurses-6.6/test/widechars.h
ncurses-6.6/test/test_addwstr.c
ncurses-6.6/test/ditto.c
ncurses-6.6/test/test_delwin.c
ncurses-6.6/test/xterm-256color.dat
ncurses-6.6/test/demo_tabs.c
ncurses-6.6/test/blue.c
ncurses-6.6/test/color_name.h
ncurses-6.6/test/cardfile.dat
ncurses-6.6/test/demo_terminfo.c
ncurses-6.6/test/bulgarian-utf8-tabs.txt
ncurses-6.6/test/test_termattrs.c
ncurses-6.6/test/package/ncurses-examples.spec
ncurses-6.6/test/package/debian/
ncurses-6.6/test/package/debian-mingw/
ncurses-6.6/test/package/mingw-ncurses-examples.spec
ncurses-6.6/test/package/debian-mingw64/
ncurses-6.6/test/package/debian-mingw64/rules
ncurses-6.6/test/package/debian-mingw64/copyright
ncurses-6.6/test/package/debian-mingw64/source/
ncurses-6.6/test/package/debian-mingw64/compat
ncurses-6.6/test/package/debian-mingw64/control
ncurses-6.6/test/package/debian-mingw64/docs
ncurses-6.6/test/package/debian-mingw64/watch
ncurses-6.6/test/package/debian-mingw64/source/format
ncurses-6.6/test/package/debian-mingw/docs
ncurses-6.6/test/package/debian-mingw/source/
ncurses-6.6/test/package/debian-mingw/watch
ncurses-6.6/test/package/debian-mingw/copyright
ncurses-6.6/test/package/debian-mingw/control
ncurses-6.6/test/package/debian-mingw/compat
ncurses-6.6/test/package/debian-mingw/rules
ncurses-6.6/test/package/debian-mingw/source/format
ncurses-6.6/test/package/debian/docs
ncurses-6.6/test/package/debian/ncursest-examples.lintian-overrides
ncurses-6.6/test/package/debian/ncurses-examples.lintian-overrides
ncurses-6.6/test/package/debian/rules
ncurses-6.6/test/package/debian/control
ncurses-6.6/test/package/debian/copyright
ncurses-6.6/test/package/debian/compat
ncurses-6.6/test/package/debian/source/
ncurses-6.6/test/package/debian/watch
ncurses-6.6/test/package/debian/source/format
ncurses-6.6/panel/panel.h
ncurses-6.6/panel/p_show.c
ncurses-6.6/panel/p_above.c
ncurses-6.6/panel/llib-lpanelt
ncurses-6.6/panel/panel.priv.h
ncurses-6.6/panel/p_below.c
ncurses-6.6/panel/modules
ncurses-6.6/panel/p_new.c
ncurses-6.6/panel/llib-lpanelw
ncurses-6.6/panel/p_delete.c
ncurses-6.6/panel/llib-lpanel
ncurses-6.6/panel/p_top.c
ncurses-6.6/panel/Makefile.in
ncurses-6.6/panel/p_hidden.c
ncurses-6.6/panel/p_bottom.c
ncurses-6.6/panel/headers
ncurses-6.6/panel/p_replace.c
ncurses-6.6/panel/p_move.c
ncurses-6.6/panel/panel.c
ncurses-6.6/panel/p_user.c
ncurses-6.6/panel/p_update.c
ncurses-6.6/panel/llib-lpaneltw
ncurses-6.6/panel/p_win.c
ncurses-6.6/panel/p_hide.c

$ cd ncurses-6.6
$ ./configure --prefix=${HOME_PREFIX}
checking for ggrep... no
checking for grep... grep
checking for egrep... grep -E
Configuring NCURSES 6.6 ABI 6 (Wed May 20 13:52:16 MSK 2026)
checking for package version... 6.6
checking for package patch date... 20251230
checking build system type... x86_64-pc-linux-gnu
checking host system type... x86_64-pc-linux-gnu
checking target system type... x86_64-pc-linux-gnu
Configuring for linux-gnu
checking for fgrep... grep -F
checking for prefix... /home/yulia/install
checking for gnat... no
checking for gnatmake... no
checking for gprconfig... no
checking for gprbuild... no
checking for gcc... gcc
checking for C compiler default output... a.out
checking whether the C compiler works... yes
checking whether we are cross compiling... no
checking for executable suffix... 
checking for object suffix... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking version of gcc... 14.2.0
checking if this is really Intel C compiler... no
checking if this is really Clang C compiler... no
checking for gcc option to accept ANSI C... none needed
checking $CFLAGS variable... ok
checking $CC variable... ok
checking how to run the C preprocessor... gcc -E
checking whether gcc needs -traditional... no
checking whether gcc understands -c and -o together... yes
checking for ldconfig... /sbin/ldconfig
checking if you want to ensure bool is consistent with C++... yes
checking for g++... g++
checking whether we are using the GNU C++ compiler... yes
checking whether g++ accepts -g... yes
checking if g++ works... yes
checking for g++... /usr/bin/g++
checking version of /usr/bin/g++... 14.2.0
checking if you want to build C++ binding and demo... yes
checking if you want to build with Ada... yes
checking if you want to install terminal database... yes
checking if you want to install manpages... yes
checking if you want to build programs such as tic... yes
checking if you want to build test-programs... yes
checking if you wish to install curses.h... yes
checking for mawk... mawk
checking for a BSD compatible install... /usr/bin/install -c
checking for lint... no
checking for cppcheck... no
checking for splint... no
checking whether ln -s works... yes
checking if ln -s -f options work... yes
checking for long file names... yes
checking if you want to use pkg-config... yes
checking for pkg-config... /usr/bin/pkg-config
checking for /usr/bin/pkg-config library directory... auto
checking for search-list... /usr/local/lib/x86_64-linux-gnu/pkgconfig /usr/local/lib/pkgconfig /usr/local/share/pkgconfig /usr/lib/x86_64-linux-gnu/pkgconfig /usr/lib/pkgconfig /usr/share/pkgconfig
checking for first directory... /usr/lib/x86_64-linux-gnu/pkgconfig
checking if we should install .pc files for /usr/bin/pkg-config... no
checking if we should assume mixed-case filenames... auto
checking if filesystem supports mixed-case filenames... yes
checking whether make sets ${MAKE}... yes
checking for ".PHONY" make-support... yes
checking for exctags... no
checking for ctags... no
checking for exetags... no
checking for etags... no
checking for ctags... no
checking for etags... no
checking for ranlib... ranlib
checking for ld... ld
checking for ar... ar
checking for nm... nm
checking for ar... (cached) ar
checking for options to update archives... -curvU
checking for an installation directory prefix... (none)
checking if installation directory prefix should be merged... no
checking if libtool -version-number should be used... yes
checking if you want to build libraries with libtool... no
checking if you want to build shared libraries... no
checking if you want to build static libraries... yes
checking if you want to build debug libraries... yes
checking if you want to build profiling libraries... no
checking for specified models...  normal debug
checking for default model... normal
checking if you want to have a library-prefix... auto
checking for PATH separator... :
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking whether exit is declared... yes
checking for dirent.h that defines DIR... yes
checking for opendir in -ldir... no
checking if you want to build a separate terminfo library... no
checking if you want to build a separate tic library... no
checking for default loader flags... (none)
checking for an rpath option... -Wl,-rpath,
checking whether to use release or ABI version in shared library file names... auto
checking which gcc option to use... -fPIC
checking if you want to link with the GPM mouse library... maybe
checking for gpm.h... no
checking if you want to use PCRE2 for regular-expressions... no
checking if you want to disable library suffixes... no
checking if you want to disable extra LDFLAGS for package-scripts... no
checking for extra suffix to append to header/library paths... (none)
checking if you wish to install ncurses overwriting curses... no
checking if external terminfo-database is used... yes
checking which terminfo source-file will be installed... ${top_srcdir}/misc/terminfo.src
checking whether to use hashed database instead of directory/tree... no
checking for list of fallback terminal descriptions... (none)
checking for tic... tic
checking for infocmp... infocmp
checking if you want modern xterm or antique... xterm-new
checking if xterm backspace-key sends BS or DEL... DEL
checking for list of terminfo directories... /home/yulia/install/share/terminfo
checking for default terminfo directory... /home/yulia/install/share/terminfo
checking if big-core option selected... yes
checking if big-strings option selected... yes
checking if you want termcap-fallback support... no
checking if ~/.terminfo is wanted... yes
checking for conventional multiuser system... yes
checking if you want to permit root to use ncurses environment variables... yes
checking if you want to permit setuid programs to access all files... yes
checking if you want to permit setuid use of ncurses environment variables... yes
checking for unistd.h... (cached) yes
checking for remove... yes
checking for unlink... yes
checking if link/symlink functions work...  link symlink
checking if tic should use symbolic links... no
checking if tic should use hard links... yes
checking if you want broken-linker support code... no
checking if tputs should process BSD-style prefix padding... no
checking if the POSIX test-macros are already defined... no
checking if this is the GNU C library... yes
checking if _DEFAULT_SOURCE can be used as a basis... yes
checking if _XOPEN_SOURCE=600 works with _DEFAULT_SOURCE... yes
checking if _XOPEN_SOURCE really is set... yes
checking if SIGWINCH is defined... yes
checking for nl_langinfo and CODESET... yes
checking if you want wide-character code... yes
checking for wchar.h... yes
checking for wctype.h... yes
checking if wchar.h can be used as is... yes
checking if wcwidth agrees graphics are single-width... yes
checking for putwc... yes
checking for btowc... yes
checking for wctob... yes
checking for wmemchr... yes
checking for mbtowc... yes
checking for wctomb... yes
checking for mblen... yes
checking for mbrlen... yes
checking for mbrtowc... yes
checking for wcsrtombs... yes
checking for mbsrtowcs... yes
checking for wcstombs... yes
checking for mbstowcs... yes
checking for wcwidth... yes
checking if we must include wchar.h to declare mbstate_t... yes
checking if we must include wchar.h to declare wchar_t... no
checking if we must include wchar.h to declare wint_t... yes
checking whether to enable _LP64 definition in curses.h... yes
checking for special C compiler options needed for large files... no
checking for _FILE_OFFSET_BITS value needed for large files... no
checking for _LARGE_FILES value needed for large files... no
checking for _LARGEFILE_SOURCE value needed for large files... no
checking for fseeko... yes
checking whether to use struct dirent64... no
checking if you want tparm not to use X/Open fixed-parameter list... yes
checking if you want to enable wattr* macros... no
checking for X11 rgb file... /usr/share/X11/rgb.txt
checking for type of bool... auto
checking for alternate terminal capabilities file... Caps
checking for type of chtype... uint32_t
checking for type of ospeed... short
checking for type of mmask-t... uint32_t
checking for size CCHARW_MAX... 5
checking for signed char... yes
checking size of signed char... 1
checking whether to use signed chars for Boolean array in term.h... no
checking for type of tparm-arg... intptr_t
checking if RCS identifiers should be compiled-in... no
checking if you want to build with function extensions... yes
checking if you want to build with SCREEN extensions... yes
checking if you want to build with terminal-driver... no
checking for extended use of const keyword... yes
checking if you want to use extended colors... yes
checking if you want to extend support for direct color... no
checking if you want to use extended mouse encoding... yes
checking if you want to use extended putwin/screendump... yes
checking if you want $NCURSES_NO_PADDING code... yes
checking if you want SIGWINCH handler... yes
checking if you want user-definable terminal capabilities like termcap... yes
checking if you want to link with the pthread library... no
checking if you want reentrant code... no
checking whether curses library structures should be opaque... yes
checking whether form library structures should be opaque... yes
checking whether menu library structures should be opaque... yes
checking whether panel library structures should be opaque... yes
checking if you want all development code... no
checking if you want to check screensize of serial terminals... no
checking if you want hard-tabs code... no
checking if you want limited support for xmc... no
checking if you do not want to assume colors are white-on-black... yes
checking if you want hashmap scrolling-optimization code... yes
checking if you want colorfgbg code... no
checking if you want to use gcc -fvisibility option... no
checking if you want interop bindings... yes
checking if you want experimental safe-sprintf code... no
checking if you want wgetch-events code... no
checking if you want to see long compiling messages... yes
checking if you want to install stripped executables... yes
checking if install accepts -p option... yes
checking if install needs to be told about ownership... no
checking if you want to specify strip-program... no
checking if you want to use C11 _Noreturn feature... no
checking if you want to turn on gcc warnings... no
checking for gcc __attribute__ directives... 
... scanf
... printf
... unused
... noreturn
checking if you want to work around bogus compiler/loader warnings... no
checking if you want to enable runtime assertions... no
checking if you want to use dmalloc for testing... no
checking if you want to use dbmalloc for testing... no
checking if you want to use valgrind for testing... no
checking if you want to perform memory-leak testing... no
checking whether to add trace feature to all models... no
checking if we want to use GNAT projects... yes
checking if -lm needed for math functions... yes
checking if -lm is available for math functions... yes
checking whether time.h and sys/time.h may both be included... yes
checking for regcomp... yes
checking for regular-expression headers... regex.h
checking for alloca.h... yes
checking for fcntl.h... yes
checking for getopt.h... yes
checking for limits.h... yes
checking for locale.h... yes
checking for malloc.h... yes
checking for math.h... yes
checking for poll.h... yes
checking for sys/auxv.h... yes
checking for sys/fsuid.h... yes
checking for sys/ioctl.h... yes
checking for sys/param.h... yes
checking for sys/poll.h... yes
checking for sys/select.h... yes
checking for sys/time.h... yes
checking for sys/times.h... yes
checking for unistd.h... (cached) yes
checking for wctype.h... (cached) yes
checking for getopt.h... (cached) yes
checking for header declaring getopt variables... unistd.h
checking if external environ is declared... no
checking if external environ exists... yes
checking for getenv... yes
checking for putenv... yes
checking for setenv... yes
checking for strdup... yes
checking if getenv returns consistent values... yes
checking if sys/time.h works with sys/select.h... yes
checking for an ANSI C-conforming const... yes
checking for inline... inline
checking if gcc supports options to tune inlining... yes
checking for signal global datatype... volatile sig_atomic_t
checking if unsigned literals are legal... yes
checking if external errno is declared... yes
checking if external errno exists... no
checking if data-only library module links... yes
checking for clock_gettime... yes
checking if clock_gettime links... yes
checking for fpathconf... yes
checking for getcwd... yes
checking for getauxval... yes
checking for getegid... yes
checking for geteuid... yes
checking for getopt... yes
checking for getuid... yes
checking for issetugid... no
checking for localeconv... yes
checking for poll... yes
checking for remove... (cached) yes
checking for select... yes
checking for setbuf... yes
checking for setbuffer... yes
checking for setfsuid... yes
checking for setvbuf... yes
checking for sigaction... yes
checking for sigvec... no
checking for snprintf... yes
checking for strdup... (cached) yes
checking for strstr... yes
checking for sysconf... yes
checking for tcgetpgrp... yes
checking for times... yes
checking for tsearch... yes
checking for vsnprintf... yes
checking if _PATH_TTYS is defined in ttyent.h... yes
checking if _PATH_TTYS file exists... no
checking for isascii... yes
checking whether sigaction needs _POSIX_SOURCE... no
checking if nanosleep really works... yes
checking for sgtty.h... yes
checking for termio.h... yes
checking for termios.h... yes
checking for unistd.h... (cached) yes
checking for sys/ioctl.h... (cached) yes
checking for sys/termio.h... no
checking whether termios.h needs _POSIX_SOURCE... no
checking for tcgetattr... yes
checking for vsscanf function or workaround... vsscanf
checking for unistd.h... (cached) yes
checking for working mkstemp... yes
checking whether setvbuf arguments are reversed... no
checking for intptr_t... yes
checking for ssize_t... yes
checking for type sigaction_t... no
checking declaration of size-change... yes
checking for memmove... yes
checking if poll really works... yes
checking if MB_LEN_MAX is usable... yes
checking for va_copy... yes
checking for pid_t... yes
checking for unistd.h... (cached) yes
checking for vfork.h... no
checking for fork... yes
checking for vfork... yes
checking for working fork... (cached) yes
checking for working vfork... (cached) yes
checking if fopen accepts explicit binary mode... yes
checking for cc_t... yes
checking for speed_t... yes
checking for tcflag_t... yes
checking for sigset_t... yes
checking for openpty in -lutil... yes
checking for openpty header... pty.h
checking if we can include stdbool.h... yes
checking for builtin bool type... no
checking if we already have C++ library... yes
checking whether /usr/bin/g++ understands -c and -o together... yes
checking how to run the C++ preprocessor... /usr/bin/g++ -E
checking for new... yes
checking for exception... yes
checking for typeinfo... yes
checking for iostream... yes
checking if iostream uses std-namespace... yes
checking for builtin bool type... yes
checking for bool... yes
checking size of bool... 1
checking for type of bool... unsigned char
checking for special defines needed for etip.h...  
checking if /usr/bin/g++ accepts override keyword... yes
checking if /usr/bin/g++ accepts parameter initialization... no
checking if /usr/bin/g++ accepts static_cast... yes
checking for wchar_t... yes
checking size of wchar_t... 4
checking for library subsets... ticlib+termlib+ext_tinfo+base+widechar+ext_funcs
checking default library suffix... w
checking default library-dependency suffix... w.a
checking default object directory... objects
checking c++ library-dependency suffix... w.a
checking if linker supports switching between static/dynamic... no
checking where we will install curses.h... ${prefix}/include/ncursesw
checking for desired basename for form library... form
checking for desired basename for menu library... menu
checking for desired basename for panel library... panel
checking for desired basename for cxx library... ncurses++
checking for src modules... ncurses progs panel menu form
checking for tbl... /usr/bin/tbl
checking if /usr/bin/tbl supports 'x' column modifier... yes
checking format of man pages...  gzip
checking for man page renaming... /home/yulia/tmp/ncurses-6.6/man/man_db.renames
checking if man page aliases will be installed... yes
checking if man page symlinks should be used... yes
checking for man page tbl... no
checking for defines to add to ncursesw6-config script...  -D_DEFAULT_SOURCE -D_XOPEN_SOURCE=600
package: ncursesw
checking for linker search path... /lib/x86_64-linux-gnu /usr/lib/x86_64-linux-gnu /lib64 /usr/lib64 /usr/local/lib /lib /usr/lib
configure: creating ./config.status
config.status: creating include/MKterm.h.awk
config.status: creating include/curses.head
config.status: creating include/ncurses_dll.h
config.status: creating include/nc_win32.h
config.status: creating include/termcap.h
config.status: creating include/unctrl.h
config.status: creating man/MKterminfo.tmp
config.status: creating man/man_db.renames
config.status: creating man/Makefile
config.status: creating include/Makefile
config.status: creating ncurses/Makefile
config.status: creating progs/Makefile
config.status: creating panel/Makefile
config.status: creating menu/Makefile
config.status: creating form/Makefile
config.status: creating test/Makefile
config.status: creating misc/Makefile
config.status: creating c++/Makefile
config.status: creating misc/run_tic.sh
config.status: creating misc/ncurses-config
config.status: creating man/ncursesw6-config.1
config.status: creating Makefile
config.status: creating include/ncurses_cfg.h
Appending rules for normal model (ncurses: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (ncurses: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (progs: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (progs: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (panel: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (panel: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (menu: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (menu: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (form: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (form: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (test: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (test: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for normal model (c++: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
Appending rules for debug model (c++: ticlib+termlib+ext_tinfo+base+widechar+ext_funcs)
creating headers.sh

** Configuration summary for NCURSES 6.6 20251230:

       extended funcs: yes
       xterm terminfo: xterm-new
           ABI suffix: w

        bin directory: /home/yulia/install/bin
        lib directory: /home/yulia/install/lib
    include directory: /home/yulia/install/include/ncursesw
        man directory: /home/yulia/install/share/man
   terminfo directory: /home/yulia/install/share/terminfo

** Include-directory is not in a standard location

$ make && make install
.. installing alias mvwaddwstr.3ncurses.gz
.. installing alias waddnwstr.3ncurses.gz
.. installing alias waddwstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/attr.3ncurses.gz
.. installing alias attr_get.3ncurses.gz
.. installing alias attr_off.3ncurses.gz
.. installing alias attroff.3ncurses.gz
.. installing alias attr_on.3ncurses.gz
.. installing alias attron.3ncurses.gz
.. installing alias attr_set.3ncurses.gz
.. installing alias attrset.3ncurses.gz
.. installing alias chgat.3ncurses.gz
.. installing alias color_set.3ncurses.gz
.. installing alias mvchgat.3ncurses.gz
.. installing alias mvwchgat.3ncurses.gz
.. installing alias standend.3ncurses.gz
.. installing alias standout.3ncurses.gz
.. installing alias wattr_get.3ncurses.gz
.. installing alias wattr_off.3ncurses.gz
.. installing alias wattroff.3ncurses.gz
.. installing alias wattr_on.3ncurses.gz
.. installing alias wattron.3ncurses.gz
.. installing alias wattr_set.3ncurses.gz
.. installing alias wattrset.3ncurses.gz
.. installing alias wchgat.3ncurses.gz
.. installing alias wcolor_set.3ncurses.gz
.. installing alias wstandend.3ncurses.gz
.. installing alias wstandout.3ncurses.gz
installing /home/yulia/install/share/man/man3/beep.3ncurses.gz
.. installing alias flash.3ncurses.gz
installing /home/yulia/install/share/man/man3/bkgd.3ncurses.gz
.. installing alias bkgdset.3ncurses.gz
.. installing alias getbkgd.3ncurses.gz
.. installing alias wbkgd.3ncurses.gz
.. installing alias wbkgdset.3ncurses.gz
installing /home/yulia/install/share/man/man3/bkgrnd.3ncurses.gz
.. installing alias bkgrndset.3ncurses.gz
.. installing alias getbkgrnd.3ncurses.gz
.. installing alias wbkgrnd.3ncurses.gz
.. installing alias wbkgrndset.3ncurses.gz
.. installing alias wgetbkgrnd.3ncurses.gz
installing /home/yulia/install/share/man/man3/border.3ncurses.gz
.. installing alias box.3ncurses.gz
.. installing alias hline.3ncurses.gz
.. installing alias mvhline.3ncurses.gz
.. installing alias mvvline.3ncurses.gz
.. installing alias mvwhline.3ncurses.gz
.. installing alias mvwvline.3ncurses.gz
.. installing alias vline.3ncurses.gz
.. installing alias wborder.3ncurses.gz
.. installing alias whline.3ncurses.gz
.. installing alias wvline.3ncurses.gz
installing /home/yulia/install/share/man/man3/border_set.3ncurses.gz
.. installing alias box_set.3ncurses.gz
.. installing alias hline_set.3ncurses.gz
.. installing alias mvhline_set.3ncurses.gz
.. installing alias mvvline_set.3ncurses.gz
.. installing alias mvwhline_set.3ncurses.gz
.. installing alias mvwvline_set.3ncurses.gz
.. installing alias vline_set.3ncurses.gz
.. installing alias wborder_set.3ncurses.gz
.. installing alias whline_set.3ncurses.gz
.. installing alias wvline_set.3ncurses.gz
installing /home/yulia/install/share/man/man3/clear.3ncurses.gz
.. installing alias clrtobot.3ncurses.gz
.. installing alias clrtoeol.3ncurses.gz
.. installing alias erase.3ncurses.gz
.. installing alias wclear.3ncurses.gz
.. installing alias wclrtobot.3ncurses.gz
.. installing alias wclrtoeol.3ncurses.gz
.. installing alias werase.3ncurses.gz
installing /home/yulia/install/share/man/man3/color.3ncurses.gz
.. installing alias A_COLOR.3ncurses.gz
.. installing alias can_change_color.3ncurses.gz
.. installing alias COLOR_BLACK.3ncurses.gz
.. installing alias COLOR_BLUE.3ncurses.gz
.. installing alias color_content.3ncurses.gz
.. installing alias COLOR_CYAN.3ncurses.gz
.. installing alias COLOR_GREEN.3ncurses.gz
.. installing alias COLOR_MAGENTA.3ncurses.gz
.. installing alias COLOR_PAIR.3ncurses.gz
.. installing alias COLOR_PAIRS.3ncurses.gz
.. installing alias COLOR_RED.3ncurses.gz
.. installing alias COLORS.3ncurses.gz
.. installing alias COLOR_WHITE.3ncurses.gz
.. installing alias COLOR_YELLOW.3ncurses.gz
.. installing alias extended_color_content.3ncurses.gz
.. installing alias extended_pair_content.3ncurses.gz
.. installing alias has_colors.3ncurses.gz
.. installing alias init_color.3ncurses.gz
.. installing alias init_extended_color.3ncurses.gz
.. installing alias init_extended_pair.3ncurses.gz
.. installing alias init_pair.3ncurses.gz
.. installing alias pair_content.3ncurses.gz
.. installing alias PAIR_NUMBER.3ncurses.gz
.. installing alias reset_color_pairs.3ncurses.gz
.. installing alias start_color.3ncurses.gz
installing /home/yulia/install/share/man/man3/delch.3ncurses.gz
.. installing alias mvdelch.3ncurses.gz
.. installing alias mvwdelch.3ncurses.gz
.. installing alias wdelch.3ncurses.gz
installing /home/yulia/install/share/man/man3/deleteln.3ncurses.gz
.. installing alias insdelln.3ncurses.gz
.. installing alias insertln.3ncurses.gz
.. installing alias wdeleteln.3ncurses.gz
.. installing alias winsdelln.3ncurses.gz
.. installing alias winsertln.3ncurses.gz
installing /home/yulia/install/share/man/man3/extensions.3ncurses.gz
.. installing alias curses_version.3ncurses.gz
.. installing alias use_extended_names.3ncurses.gz
installing /home/yulia/install/share/man/man3/get_wch.3ncurses.gz
.. installing alias mvget_wch.3ncurses.gz
.. installing alias mvwget_wch.3ncurses.gz
.. installing alias unget_wch.3ncurses.gz
.. installing alias wget_wch.3ncurses.gz
installing /home/yulia/install/share/man/man3/get_wstr.3ncurses.gz
.. installing alias getn_wstr.3ncurses.gz
.. installing alias mvgetn_wstr.3ncurses.gz
.. installing alias mvget_wstr.3ncurses.gz
.. installing alias mvwgetn_wstr.3ncurses.gz
.. installing alias mvwget_wstr.3ncurses.gz
.. installing alias wgetn_wstr.3ncurses.gz
.. installing alias wget_wstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/getcchar.3ncurses.gz
.. installing alias setcchar.3ncurses.gz
installing /home/yulia/install/share/man/man3/getch.3ncurses.gz
.. installing alias has_key.3ncurses.gz
.. installing alias mvgetch.3ncurses.gz
.. installing alias mvwgetch.3ncurses.gz
.. installing alias ungetch.3ncurses.gz
.. installing alias wgetch.3ncurses.gz
installing /home/yulia/install/share/man/man3/getstr.3ncurses.gz
.. installing alias getnstr.3ncurses.gz
.. installing alias mvgetnstr.3ncurses.gz
.. installing alias mvgetstr.3ncurses.gz
.. installing alias mvwgetnstr.3ncurses.gz
.. installing alias mvwgetstr.3ncurses.gz
.. installing alias wgetnstr.3ncurses.gz
.. installing alias wgetstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/getyx.3ncurses.gz
.. installing alias getbegyx.3ncurses.gz
.. installing alias getmaxyx.3ncurses.gz
.. installing alias getparyx.3ncurses.gz
installing /home/yulia/install/share/man/man3/in_wch.3ncurses.gz
.. installing alias mvin_wch.3ncurses.gz
.. installing alias mvwin_wch.3ncurses.gz
.. installing alias win_wch.3ncurses.gz
installing /home/yulia/install/share/man/man3/in_wchstr.3ncurses.gz
.. installing alias in_wchnstr.3ncurses.gz
.. installing alias mvin_wchnstr.3ncurses.gz
.. installing alias mvin_wchstr.3ncurses.gz
.. installing alias mvwin_wchnstr.3ncurses.gz
.. installing alias mvwin_wchstr.3ncurses.gz
.. installing alias win_wchnstr.3ncurses.gz
.. installing alias win_wchstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/inch.3ncurses.gz
.. installing alias mvinch.3ncurses.gz
.. installing alias mvwinch.3ncurses.gz
.. installing alias winch.3ncurses.gz
installing /home/yulia/install/share/man/man3/inchstr.3ncurses.gz
.. installing alias inchnstr.3ncurses.gz
.. installing alias mvinchnstr.3ncurses.gz
.. installing alias mvinchstr.3ncurses.gz
.. installing alias mvwinchnstr.3ncurses.gz
.. installing alias mvwinchstr.3ncurses.gz
.. installing alias winchnstr.3ncurses.gz
.. installing alias winchstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/initscr.3ncurses.gz
.. installing alias delscreen.3ncurses.gz
.. installing alias endwin.3ncurses.gz
.. installing alias isendwin.3ncurses.gz
.. installing alias newterm.3ncurses.gz
.. installing alias set_term.3ncurses.gz
installing /home/yulia/install/share/man/man3/inopts.3ncurses.gz
.. installing alias cbreak.3ncurses.gz
.. installing alias echo.3ncurses.gz
.. installing alias halfdelay.3ncurses.gz
.. installing alias intrflush.3ncurses.gz
.. installing alias is_cbreak.3ncurses.gz
.. installing alias is_echo.3ncurses.gz
.. installing alias is_nl.3ncurses.gz
.. installing alias is_raw.3ncurses.gz
.. installing alias keypad.3ncurses.gz
.. installing alias meta.3ncurses.gz
.. installing alias nl.3ncurses.gz
.. installing alias nocbreak.3ncurses.gz
.. installing alias nodelay.3ncurses.gz
.. installing alias noecho.3ncurses.gz
.. installing alias nonl.3ncurses.gz
.. installing alias noqiflush.3ncurses.gz
.. installing alias noraw.3ncurses.gz
.. installing alias notimeout.3ncurses.gz
.. installing alias qiflush.3ncurses.gz
.. installing alias raw.3ncurses.gz
.. installing alias timeout.3ncurses.gz
.. installing alias typeahead.3ncurses.gz
.. installing alias wtimeout.3ncurses.gz
installing /home/yulia/install/share/man/man3/ins_wch.3ncurses.gz
.. installing alias mvins_wch.3ncurses.gz
.. installing alias mvwins_wch.3ncurses.gz
.. installing alias wins_wch.3ncurses.gz
installing /home/yulia/install/share/man/man3/ins_wstr.3ncurses.gz
.. installing alias ins_nwstr.3ncurses.gz
.. installing alias mvins_nwstr.3ncurses.gz
.. installing alias mvins_wstr.3ncurses.gz
.. installing alias mvwins_nwstr.3ncurses.gz
.. installing alias mvwins_wstr.3ncurses.gz
.. installing alias wins_nwstr.3ncurses.gz
.. installing alias wins_wstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/insch.3ncurses.gz
.. installing alias mvinsch.3ncurses.gz
.. installing alias mvwinsch.3ncurses.gz
.. installing alias winsch.3ncurses.gz
installing /home/yulia/install/share/man/man3/insstr.3ncurses.gz
.. installing alias insnstr.3ncurses.gz
.. installing alias mvinsnstr.3ncurses.gz
.. installing alias mvinsstr.3ncurses.gz
.. installing alias mvwinsnstr.3ncurses.gz
.. installing alias mvwinsstr.3ncurses.gz
.. installing alias winsnstr.3ncurses.gz
.. installing alias winsstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/instr.3ncurses.gz
.. installing alias innstr.3ncurses.gz
.. installing alias mvinnstr.3ncurses.gz
.. installing alias mvinstr.3ncurses.gz
.. installing alias mvwinnstr.3ncurses.gz
.. installing alias mvwinstr.3ncurses.gz
.. installing alias winnstr.3ncurses.gz
.. installing alias winstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/inwstr.3ncurses.gz
.. installing alias innwstr.3ncurses.gz
.. installing alias mvinnwstr.3ncurses.gz
.. installing alias mvinwstr.3ncurses.gz
.. installing alias mvwinnwstr.3ncurses.gz
.. installing alias mvwinwstr.3ncurses.gz
.. installing alias winnwstr.3ncurses.gz
.. installing alias winwstr.3ncurses.gz
installing /home/yulia/install/share/man/man3/kernel.3ncurses.gz
.. installing alias curs_set.3ncurses.gz
.. installing alias def_prog_mode.3ncurses.gz
.. installing alias def_shell_mode.3ncurses.gz
.. installing alias getsyx.3ncurses.gz
.. installing alias mvcur.3ncurses.gz
.. installing alias napms.3ncurses.gz
.. installing alias reset_prog_mode.3ncurses.gz
.. installing alias reset_shell_mode.3ncurses.gz
.. installing alias resetty.3ncurses.gz
.. installing alias ripoffline.3ncurses.gz
.. installing alias savetty.3ncurses.gz
.. installing alias setsyx.3ncurses.gz
installing /home/yulia/install/share/man/man3/legacy.3ncurses.gz
.. installing alias getattrs.3ncurses.gz
.. installing alias getbegx.3ncurses.gz
.. installing alias getbegy.3ncurses.gz
.. installing alias getcurx.3ncurses.gz
.. installing alias getcury.3ncurses.gz
.. installing alias getmaxx.3ncurses.gz
.. installing alias getmaxy.3ncurses.gz
.. installing alias getparx.3ncurses.gz
.. installing alias getpary.3ncurses.gz
installing /home/yulia/install/share/man/man3/memleaks.3ncurses.gz
.. installing alias exit_curses.3ncurses.gz
.. installing alias exit_terminfo.3ncurses.gz
.. installing alias _nc_freeall.3ncurses.gz
.. installing alias _nc_free_and_exit.3ncurses.gz
.. installing alias _nc_free_tinfo.3ncurses.gz
installing /home/yulia/install/share/man/man3/mouse.3ncurses.gz
.. installing alias getmouse.3ncurses.gz
.. installing alias has_mouse.3ncurses.gz
.. installing alias MEVENT.3ncurses.gz
.. installing alias mmask_t.3ncurses.gz
.. installing alias mouseinterval.3ncurses.gz
.. installing alias mousemask.3ncurses.gz
.. installing alias mouse_trafo.3ncurses.gz
.. installing alias ungetmouse.3ncurses.gz
.. installing alias wenclose.3ncurses.gz
.. installing alias wmouse_trafo.3ncurses.gz
installing /home/yulia/install/share/man/man3/move.3ncurses.gz
.. installing alias wmove.3ncurses.gz
installing /home/yulia/install/share/man/man3/opaque.3ncurses.gz
.. installing alias is_cleared.3ncurses.gz
.. installing alias is_idcok.3ncurses.gz
.. installing alias is_idlok.3ncurses.gz
.. installing alias is_immedok.3ncurses.gz
.. installing alias is_keypad.3ncurses.gz
.. installing alias is_leaveok.3ncurses.gz
.. installing alias is_nodelay.3ncurses.gz
.. installing alias is_notimeout.3ncurses.gz
.. installing alias is_pad.3ncurses.gz
.. installing alias is_scrollok.3ncurses.gz
.. installing alias is_subwin.3ncurses.gz
.. installing alias is_syncok.3ncurses.gz
.. installing alias wgetdelay.3ncurses.gz
.. installing alias wgetparent.3ncurses.gz
.. installing alias wgetscrreg.3ncurses.gz
installing /home/yulia/install/share/man/man3/outopts.3ncurses.gz
.. installing alias clearok.3ncurses.gz
.. installing alias idcok.3ncurses.gz
.. installing alias idlok.3ncurses.gz
.. installing alias immedok.3ncurses.gz
.. installing alias leaveok.3ncurses.gz
.. installing alias scrollok.3ncurses.gz
.. installing alias setscrreg.3ncurses.gz
.. installing alias wsetscrreg.3ncurses.gz
installing /home/yulia/install/share/man/man3/overlay.3ncurses.gz
.. installing alias copywin.3ncurses.gz
.. installing alias overwrite.3ncurses.gz
installing /home/yulia/install/share/man/man3/pad.3ncurses.gz
.. installing alias newpad.3ncurses.gz
.. installing alias pechochar.3ncurses.gz
.. installing alias pecho_wchar.3ncurses.gz
.. installing alias pnoutrefresh.3ncurses.gz
.. installing alias prefresh.3ncurses.gz
.. installing alias subpad.3ncurses.gz
installing /home/yulia/install/share/man/man3/print.3ncurses.gz
.. installing alias mcprint.3ncurses.gz
installing /home/yulia/install/share/man/man3/printw.3ncurses.gz
.. installing alias mvprintw.3ncurses.gz
.. installing alias mvwprintw.3ncurses.gz
.. installing alias vw_printw.3ncurses.gz
.. installing alias vwprintw.3ncurses.gz
.. installing alias wprintw.3ncurses.gz
installing /home/yulia/install/share/man/man3/refresh.3ncurses.gz
.. installing alias doupdate.3ncurses.gz
.. installing alias redrawwin.3ncurses.gz
.. installing alias wnoutrefresh.3ncurses.gz
.. installing alias wredrawln.3ncurses.gz
.. installing alias wrefresh.3ncurses.gz
installing /home/yulia/install/share/man/man3/scanw.3ncurses.gz
.. installing alias mvscanw.3ncurses.gz
.. installing alias mvwscanw.3ncurses.gz
.. installing alias vw_scanw.3ncurses.gz
.. installing alias vwscanw.3ncurses.gz
.. installing alias wscanw.3ncurses.gz
installing /home/yulia/install/share/man/man3/scr_dump.3ncurses.gz
.. installing alias scr_init.3ncurses.gz
.. installing alias scr_restore.3ncurses.gz
.. installing alias scr_set.3ncurses.gz
installing /home/yulia/install/share/man/man3/scroll.3ncurses.gz
.. installing alias scrl.3ncurses.gz
.. installing alias wscrl.3ncurses.gz
installing /home/yulia/install/share/man/man3/slk.3ncurses.gz
.. installing alias extended_slk_color.3ncurses.gz
.. installing alias slk_attr.3ncurses.gz
.. installing alias slk_attr_off.3ncurses.gz
.. installing alias slk_attroff.3ncurses.gz
.. installing alias slk_attr_on.3ncurses.gz
.. installing alias slk_attron.3ncurses.gz
.. installing alias slk_attr_set.3ncurses.gz
.. installing alias slk_attrset.3ncurses.gz
.. installing alias slk_clear.3ncurses.gz
.. installing alias slk_color.3ncurses.gz
.. installing alias slk_init.3ncurses.gz
.. installing alias slk_label.3ncurses.gz
.. installing alias slk_noutrefresh.3ncurses.gz
.. installing alias slk_refresh.3ncurses.gz
.. installing alias slk_restore.3ncurses.gz
.. installing alias slk_set.3ncurses.gz
.. installing alias slk_touch.3ncurses.gz
.. installing alias slk_wset.3ncurses.gz
installing /home/yulia/install/share/man/man3/sp_funcs.3ncurses.gz
.. installing alias alloc_pair_sp.3ncurses.gz
.. installing alias assume_default_colors_sp.3ncurses.gz
.. installing alias baudrate_sp.3ncurses.gz
.. installing alias beep_sp.3ncurses.gz
.. installing alias can_change_color_sp.3ncurses.gz
.. installing alias cbreak_sp.3ncurses.gz
.. installing alias ceiling_panel.3ncurses.gz
.. installing alias color_content_sp.3ncurses.gz
.. installing alias curs_set_sp.3ncurses.gz
.. installing alias curs_sp_funcs.3ncurses.gz
.. installing alias define_key_sp.3ncurses.gz
.. installing alias def_prog_mode_sp.3ncurses.gz
.. installing alias def_shell_mode_sp.3ncurses.gz
.. installing alias delay_output_sp.3ncurses.gz
.. installing alias del_curterm_sp.3ncurses.gz
.. installing alias doupdate_sp.3ncurses.gz
.. installing alias echo_sp.3ncurses.gz
.. installing alias endwin_sp.3ncurses.gz
.. installing alias erasechar_sp.3ncurses.gz
.. installing alias erasewchar_sp.3ncurses.gz
.. installing alias extended_color_content_sp.3ncurses.gz
.. installing alias extended_pair_content_sp.3ncurses.gz
.. installing alias extended_slk_color_sp.3ncurses.gz
.. installing alias filter_sp.3ncurses.gz
.. installing alias find_pair_sp.3ncurses.gz
.. installing alias flash_sp.3ncurses.gz
.. installing alias flushinp_sp.3ncurses.gz
.. installing alias free_pair_sp.3ncurses.gz
.. installing alias get_escdelay_sp.3ncurses.gz
.. installing alias getmouse_sp.3ncurses.gz
.. installing alias getwin_sp.3ncurses.gz
.. installing alias ground_panel.3ncurses.gz
.. installing alias halfdelay_sp.3ncurses.gz
.. installing alias has_colors_sp.3ncurses.gz
.. installing alias has_ic_sp.3ncurses.gz
.. installing alias has_il_sp.3ncurses.gz
.. installing alias has_key_sp.3ncurses.gz
.. installing alias has_mouse_sp.3ncurses.gz
.. installing alias init_color_sp.3ncurses.gz
.. installing alias init_extended_color_sp.3ncurses.gz
.. installing alias init_extended_pair_sp.3ncurses.gz
.. installing alias init_pair_sp.3ncurses.gz
.. installing alias intrflush_sp.3ncurses.gz
.. installing alias is_cbreak_sp.3ncurses.gz
.. installing alias is_echo_sp.3ncurses.gz
.. installing alias isendwin_sp.3ncurses.gz
.. installing alias is_nl_sp.3ncurses.gz
.. installing alias is_raw_sp.3ncurses.gz
.. installing alias is_term_resized_sp.3ncurses.gz
.. installing alias keybound_sp.3ncurses.gz
.. installing alias key_defined_sp.3ncurses.gz
.. installing alias keyname_sp.3ncurses.gz
.. installing alias keyok_sp.3ncurses.gz
.. installing alias killchar_sp.3ncurses.gz
.. installing alias killwchar_sp.3ncurses.gz
.. installing alias longname_sp.3ncurses.gz
.. installing alias mcprint_sp.3ncurses.gz
.. installing alias mouseinterval_sp.3ncurses.gz
.. installing alias mousemask_sp.3ncurses.gz
.. installing alias mvcur_sp.3ncurses.gz
.. installing alias napms_sp.3ncurses.gz
.. installing alias new_form_sp.3ncurses.gz
.. installing alias new_menu_sp.3ncurses.gz
.. installing alias newpad_sp.3ncurses.gz
.. installing alias new_prescr.3ncurses.gz
.. installing alias newterm_sp.3ncurses.gz
.. installing alias newwin_sp.3ncurses.gz
.. installing alias nl_sp.3ncurses.gz
.. installing alias nocbreak_sp.3ncurses.gz
.. installing alias noecho_sp.3ncurses.gz
.. installing alias nofilter_sp.3ncurses.gz
.. installing alias nonl_sp.3ncurses.gz
.. installing alias noqiflush_sp.3ncurses.gz
.. installing alias noraw_sp.3ncurses.gz
.. installing alias pair_content_sp.3ncurses.gz
.. installing alias putp_sp.3ncurses.gz
.. installing alias qiflush_sp.3ncurses.gz
.. installing alias raw_sp.3ncurses.gz
.. installing alias reset_color_pairs_sp.3ncurses.gz
.. installing alias reset_prog_mode_sp.3ncurses.gz
.. installing alias reset_shell_mode_sp.3ncurses.gz
.. installing alias resetty_sp.3ncurses.gz
.. installing alias resize_term_sp.3ncurses.gz
.. installing alias resizeterm_sp.3ncurses.gz
.. installing alias restartterm_sp.3ncurses.gz
.. installing alias ripoffline_sp.3ncurses.gz
.. installing alias savetty_sp.3ncurses.gz
.. installing alias scr_init_sp.3ncurses.gz
.. installing alias scr_restore_sp.3ncurses.gz
.. installing alias scr_set_sp.3ncurses.gz
.. installing alias set_curterm_sp.3ncurses.gz
.. installing alias set_escdelay_sp.3ncurses.gz
.. installing alias set_tabsize_sp.3ncurses.gz
.. installing alias slk_attroff_sp.3ncurses.gz
.. installing alias slk_attron_sp.3ncurses.gz
.. installing alias slk_attr_set_sp.3ncurses.gz
.. installing alias slk_attrset_sp.3ncurses.gz
.. installing alias slk_attr_sp.3ncurses.gz
.. installing alias slk_clear_sp.3ncurses.gz
.. installing alias slk_color_sp.3ncurses.gz
.. installing alias slk_init_sp.3ncurses.gz
.. installing alias slk_label_sp.3ncurses.gz
.. installing alias slk_noutrefresh_sp.3ncurses.gz
.. installing alias slk_refresh_sp.3ncurses.gz
.. installing alias slk_restore_sp.3ncurses.gz
.. installing alias slk_set_sp.3ncurses.gz
.. installing alias slk_touch_sp.3ncurses.gz
.. installing alias start_color_sp.3ncurses.gz
.. installing alias term_attrs_sp.3ncurses.gz
.. installing alias termattrs_sp.3ncurses.gz
.. installing alias termname_sp.3ncurses.gz
.. installing alias tgetent_sp.3ncurses.gz
.. installing alias tgetflag_sp.3ncurses.gz
.. installing alias tgetnum_sp.3ncurses.gz
.. installing alias tgetstr_sp.3ncurses.gz
.. installing alias tgoto_sp.3ncurses.gz
.. installing alias tigetflag_sp.3ncurses.gz
.. installing alias tigetnum_sp.3ncurses.gz
.. installing alias tigetstr_sp.3ncurses.gz
.. installing alias tparm_sp.3ncurses.gz
.. installing alias tputs_sp.3ncurses.gz
.. installing alias typeahead_sp.3ncurses.gz
.. installing alias unctrl_sp.3ncurses.gz
.. installing alias ungetch_sp.3ncurses.gz
.. installing alias ungetmouse_sp.3ncurses.gz
.. installing alias unget_wch_sp.3ncurses.gz
.. installing alias update_panels_sp.3ncurses.gz
.. installing alias use_default_colors_sp.3ncurses.gz
.. installing alias use_env_sp.3ncurses.gz
.. installing alias use_legacy_coding_sp.3ncurses.gz
.. installing alias use_tioctl_sp.3ncurses.gz
.. installing alias vid_attr_sp.3ncurses.gz
.. installing alias vidattr_sp.3ncurses.gz
.. installing alias vid_puts_sp.3ncurses.gz
.. installing alias vidputs_sp.3ncurses.gz
.. installing alias wunctrl_sp.3ncurses.gz
installing /home/yulia/install/share/man/man3/termattrs.3ncurses.gz
.. installing alias baudrate.3ncurses.gz
.. installing alias erasechar.3ncurses.gz
.. installing alias erasewchar.3ncurses.gz
.. installing alias has_ic.3ncurses.gz
.. installing alias has_il.3ncurses.gz
.. installing alias killchar.3ncurses.gz
.. installing alias killwchar.3ncurses.gz
.. installing alias longname.3ncurses.gz
.. installing alias term_attrs.3ncurses.gz
.. installing alias termname.3ncurses.gz
installing /home/yulia/install/share/man/man3/termcap.3ncurses.gz
.. installing alias BC.3ncurses.gz
.. installing alias ospeed.3ncurses.gz
.. installing alias PC.3ncurses.gz
.. installing alias tgetent.3ncurses.gz
.. installing alias tgetflag.3ncurses.gz
.. installing alias tgetnum.3ncurses.gz
.. installing alias tgetstr.3ncurses.gz
.. installing alias tgoto.3ncurses.gz
.. installing alias tputs.3ncurses.gz
.. installing alias UP.3ncurses.gz
installing /home/yulia/install/share/man/man3/terminfo.3ncurses.gz
.. installing alias del_curterm.3ncurses.gz
.. installing alias putp.3ncurses.gz
.. installing alias restartterm.3ncurses.gz
.. installing alias set_curterm.3ncurses.gz
.. installing alias setterm.3ncurses.gz
.. installing alias setupterm.3ncurses.gz
.. installing alias tigetflag.3ncurses.gz
.. installing alias tigetnum.3ncurses.gz
.. installing alias tigetstr.3ncurses.gz
.. installing alias tiparm.3ncurses.gz
.. installing alias tiparm_s.3ncurses.gz
.. installing alias tiscan_s.3ncurses.gz
.. installing alias tparm.3ncurses.gz
.. installing alias tputs.3ncurses.gz
.. installing alias vid_attr.3ncurses.gz
.. installing alias vidattr.3ncurses.gz
.. installing alias vid_puts.3ncurses.gz
.. installing alias vidputs.3ncurses.gz
installing /home/yulia/install/share/man/man3/threads.3ncurses.gz
.. installing alias get_escdelay.3ncurses.gz
.. installing alias NCURSES_SCREEN_CB.3ncurses.gz
.. installing alias NCURSES_WINDOW_CB.3ncurses.gz
.. installing alias set_escdelay.3ncurses.gz
.. installing alias set_tabsize.3ncurses.gz
.. installing alias use_screen.3ncurses.gz
.. installing alias use_window.3ncurses.gz
installing /home/yulia/install/share/man/man3/touch.3ncurses.gz
.. installing alias is_linetouched.3ncurses.gz
.. installing alias is_wintouched.3ncurses.gz
.. installing alias touchline.3ncurses.gz
.. installing alias touchwin.3ncurses.gz
.. installing alias untouchwin.3ncurses.gz
.. installing alias wtouchln.3ncurses.gz
installing /home/yulia/install/share/man/man3/trace.3ncurses.gz
.. installing alias curses_trace.3ncurses.gz
.. installing alias _nc_tracebits.3ncurses.gz
.. installing alias _traceattr.3ncurses.gz
.. installing alias _traceattr2.3ncurses.gz
.. installing alias _tracecchar_t.3ncurses.gz
.. installing alias _tracecchar_t2.3ncurses.gz
.. installing alias _tracechar.3ncurses.gz
.. installing alias _tracechtype.3ncurses.gz
.. installing alias _tracechtype2.3ncurses.gz
.. installing alias _tracedump.3ncurses.gz
.. installing alias _tracef.3ncurses.gz
.. installing alias _tracemouse.3ncurses.gz
installing /home/yulia/install/share/man/man3/util.3ncurses.gz
.. installing alias delay_output.3ncurses.gz
.. installing alias filter.3ncurses.gz
.. installing alias flushinp.3ncurses.gz
.. installing alias getwin.3ncurses.gz
.. installing alias key_name.3ncurses.gz
.. installing alias keyname.3ncurses.gz
.. installing alias nofilter.3ncurses.gz
.. installing alias putwin.3ncurses.gz
.. installing alias unctrl.3ncurses.gz
.. installing alias use_env.3ncurses.gz
.. installing alias use_tioctl.3ncurses.gz
.. installing alias wunctrl.3ncurses.gz
installing /home/yulia/install/share/man/man3/curses_variables.3ncurses.gz
.. installing alias attr_t.3ncurses.gz
.. installing alias bool.3ncurses.gz
.. installing alias cchar_t.3ncurses.gz
.. installing alias CCHARW_MAX.3ncurses.gz
.. installing alias chtype.3ncurses.gz
.. installing alias COLOR_PAIRS.3ncurses.gz
.. installing alias COLORS.3ncurses.gz
.. installing alias COLS.3ncurses.gz
.. installing alias curscr.3ncurses.gz
.. installing alias ERR.3ncurses.gz
.. installing alias ESCDELAY.3ncurses.gz
.. installing alias FALSE.3ncurses.gz
.. installing alias LINES.3ncurses.gz
.. installing alias newscr.3ncurses.gz
.. installing alias OK.3ncurses.gz
.. installing alias SCREEN.3ncurses.gz
.. installing alias stdscr.3ncurses.gz
.. installing alias TABSIZE.3ncurses.gz
.. installing alias TRUE.3ncurses.gz
.. installing alias WINDOW.3ncurses.gz
installing /home/yulia/install/share/man/man3/window.3ncurses.gz
.. installing alias delwin.3ncurses.gz
.. installing alias derwin.3ncurses.gz
.. installing alias dupwin.3ncurses.gz
.. installing alias mvderwin.3ncurses.gz
.. installing alias mvwin.3ncurses.gz
.. installing alias newwin.3ncurses.gz
.. installing alias subwin.3ncurses.gz
.. installing alias syncok.3ncurses.gz
.. installing alias wcursyncup.3ncurses.gz
.. installing alias wsyncdown.3ncurses.gz
.. installing alias wsyncup.3ncurses.gz
installing /home/yulia/install/share/man/man3/default_colors.3ncurses.gz
.. installing alias assume_default_colors.3ncurses.gz
.. installing alias use_default_colors.3ncurses.gz
installing /home/yulia/install/share/man/man3/define_key.3ncurses.gz
installing /home/yulia/install/share/man/man3/form.3form.gz
installing /home/yulia/install/share/man/man3/cursor.3form.gz
.. installing alias pos_form_cursor.3form.gz
installing /home/yulia/install/share/man/man3/data.3form.gz
.. installing alias data_ahead.3form.gz
.. installing alias data_behind.3form.gz
installing /home/yulia/install/share/man/man3/driver.3form.gz
.. installing alias form_driver.3form.gz
.. installing alias form_driver_w.3form.gz
installing /home/yulia/install/share/man/man3/field.3form.gz
.. installing alias field_count.3form.gz
.. installing alias form_field.3form.gz
.. installing alias form_fields.3form.gz
.. installing alias move_field.3form.gz
.. installing alias set_form_fields.3form.gz
installing /home/yulia/install/share/man/man3/field_attributes.3form.gz
.. installing alias field_back.3form.gz
.. installing alias field_fore.3form.gz
.. installing alias field_pad.3form.gz
.. installing alias form_field_attributes.3form.gz
.. installing alias set_field_back.3form.gz
.. installing alias set_field_fore.3form.gz
.. installing alias set_field_pad.3form.gz
installing /home/yulia/install/share/man/man3/field_buffer.3form.gz
.. installing alias field_status.3form.gz
.. installing alias form_field_buffer.3form.gz
.. installing alias set_field_buffer.3form.gz
.. installing alias set_field_status.3form.gz
.. installing alias set_max_field.3form.gz
installing /home/yulia/install/share/man/man3/field_info.3form.gz
.. installing alias dynamic_field_info.3form.gz
installing /home/yulia/install/share/man/man3/field_just.3form.gz
.. installing alias set_field_just.3form.gz
installing /home/yulia/install/share/man/man3/field_new.3form.gz
.. installing alias dup_field.3form.gz
.. installing alias free_field.3form.gz
.. installing alias link_field.3form.gz
.. installing alias new_field.3form.gz
installing /home/yulia/install/share/man/man3/field_opts.3form.gz
.. installing alias field_opts_off.3form.gz
.. installing alias field_opts_on.3form.gz
.. installing alias set_field_opts.3form.gz
installing /home/yulia/install/share/man/man3/field_userptr.3form.gz
.. installing alias set_field_userptr.3form.gz
installing /home/yulia/install/share/man/man3/field_validation.3form.gz
.. installing alias field_arg.3form.gz
.. installing alias field_type.3form.gz
.. installing alias form_field_validation.3form.gz
.. installing alias set_field_type.3form.gz
installing /home/yulia/install/share/man/man3/fieldtype.3form.gz
.. installing alias form_fieldtype.3form.gz
.. installing alias free_fieldtype.3form.gz
.. installing alias link_fieldtype.3form.gz
.. installing alias new_fieldtype.3form.gz
.. installing alias set_fieldtype_arg.3form.gz
.. installing alias set_fieldtype_choice.3form.gz
installing /home/yulia/install/share/man/man3/hook.3form.gz
.. installing alias field_init.3form.gz
.. installing alias field_term.3form.gz
.. installing alias form_hook.3form.gz
.. installing alias form_init.3form.gz
.. installing alias form_term.3form.gz
.. installing alias set_field_init.3form.gz
.. installing alias set_field_term.3form.gz
.. installing alias set_form_init.3form.gz
.. installing alias set_form_term.3form.gz
installing /home/yulia/install/share/man/man3/new.3form.gz
.. installing alias free_form.3form.gz
.. installing alias new_form.3form.gz
installing /home/yulia/install/share/man/man3/new_page.3form.gz
.. installing alias set_new_page.3form.gz
installing /home/yulia/install/share/man/man3/opts.3form.gz
.. installing alias form_opts.3form.gz
.. installing alias form_opts_off.3form.gz
.. installing alias form_opts_on.3form.gz
.. installing alias set_form_opts.3form.gz
installing /home/yulia/install/share/man/man3/page.3form.gz
.. installing alias current_field.3form.gz
.. installing alias field_index.3form.gz
.. installing alias form_page.3form.gz
.. installing alias set_current_field.3form.gz
.. installing alias set_form_page.3form.gz
.. installing alias unfocus_current_field.3form.gz
installing /home/yulia/install/share/man/man3/post.3form.gz
.. installing alias post_form.3form.gz
.. installing alias unpost_form.3form.gz
installing /home/yulia/install/share/man/man3/requestname.3form.gz
.. installing alias form_request_by_name.3form.gz
.. installing alias form_request_name.3form.gz
installing /home/yulia/install/share/man/man3/userptr.3form.gz
.. installing alias form_userptr.3form.gz
.. installing alias set_form_userptr.3form.gz
installing /home/yulia/install/share/man/man3/form_variables.3form.gz
.. installing alias TYPE_ALNUM.3form.gz
.. installing alias TYPE_ALPHA.3form.gz
.. installing alias TYPE_ENUM.3form.gz
.. installing alias TYPE_INTEGER.3form.gz
.. installing alias TYPE_IPV4.3form.gz
.. installing alias TYPE_NUMERIC.3form.gz
.. installing alias TYPE_REGEXP.3form.gz
installing /home/yulia/install/share/man/man3/win.3form.gz
.. installing alias form_sub.3form.gz
.. installing alias form_win.3form.gz
.. installing alias scale_form.3form.gz
.. installing alias set_form_sub.3form.gz
.. installing alias set_form_win.3form.gz
installing /home/yulia/install/share/man/man1/infocmp.1.gz
installing /home/yulia/install/share/man/man1/infotocap.1.gz
installing /home/yulia/install/share/man/man3/key_defined.3ncurses.gz
installing /home/yulia/install/share/man/man3/keybound.3ncurses.gz
installing /home/yulia/install/share/man/man3/keyok.3ncurses.gz
installing /home/yulia/install/share/man/man3/legacy_coding.3ncurses.gz
.. installing alias use_legacy_coding.3ncurses.gz
installing /home/yulia/install/share/man/man3/menu.3menu.gz
installing /home/yulia/install/share/man/man3/attributes.3menu.gz
.. installing alias menu_back.3menu.gz
.. installing alias menu_fore.3menu.gz
.. installing alias menu_grey.3menu.gz
.. installing alias menu_pad.3menu.gz
.. installing alias set_menu_back.3menu.gz
.. installing alias set_menu_fore.3menu.gz
.. installing alias set_menu_grey.3menu.gz
.. installing alias set_menu_pad.3menu.gz
installing /home/yulia/install/share/man/man3/cursor.3menu.gz
.. installing alias pos_menu_cursor.3menu.gz
installing /home/yulia/install/share/man/man3/driver.3menu.gz
.. installing alias menu_driver.3menu.gz
installing /home/yulia/install/share/man/man3/format.3menu.gz
.. installing alias menu_format.3menu.gz
.. installing alias set_menu_format.3menu.gz
installing /home/yulia/install/share/man/man3/hook.3menu.gz
.. installing alias item_init.3menu.gz
.. installing alias item_term.3menu.gz
.. installing alias menu_hook.3menu.gz
.. installing alias menu_init.3menu.gz
.. installing alias menu_term.3menu.gz
.. installing alias set_item_init.3menu.gz
.. installing alias set_item_term.3menu.gz
.. installing alias set_menu_init.3menu.gz
.. installing alias set_menu_term.3menu.gz
installing /home/yulia/install/share/man/man3/items.3menu.gz
.. installing alias item_count.3menu.gz
.. installing alias menu_items.3menu.gz
.. installing alias set_menu_items.3menu.gz
installing /home/yulia/install/share/man/man3/mark.3menu.gz
.. installing alias menu_mark.3menu.gz
.. installing alias set_menu_mark.3menu.gz
installing /home/yulia/install/share/man/man3/new.3menu.gz
.. installing alias free_menu.3menu.gz
.. installing alias new_menu.3menu.gz
installing /home/yulia/install/share/man/man3/opts.3menu.gz
.. installing alias menu_opts.3menu.gz
.. installing alias menu_opts_off.3menu.gz
.. installing alias menu_opts_on.3menu.gz
.. installing alias set_menu_opts.3menu.gz
installing /home/yulia/install/share/man/man3/pattern.3menu.gz
.. installing alias menu_pattern.3menu.gz
.. installing alias set_menu_pattern.3menu.gz
installing /home/yulia/install/share/man/man3/post.3menu.gz
.. installing alias post_menu.3menu.gz
.. installing alias unpost_menu.3menu.gz
installing /home/yulia/install/share/man/man3/requestname.3menu.gz
.. installing alias menu_request_by_name.3menu.gz
.. installing alias menu_request_name.3menu.gz
installing /home/yulia/install/share/man/man3/spacing.3menu.gz
.. installing alias menu_spacing.3menu.gz
.. installing alias set_menu_spacing.3menu.gz
installing /home/yulia/install/share/man/man3/userptr.3menu.gz
.. installing alias menu_userptr.3menu.gz
.. installing alias set_menu_userptr.3menu.gz
installing /home/yulia/install/share/man/man3/win.3menu.gz
.. installing alias menu_sub.3menu.gz
.. installing alias menu_win.3menu.gz
.. installing alias scale_menu.3menu.gz
.. installing alias set_menu_sub.3menu.gz
.. installing alias set_menu_win.3menu.gz
installing /home/yulia/install/share/man/man3/menu_current.3menu.gz
.. installing alias current_item.3menu.gz
.. installing alias item_index.3menu.gz
.. installing alias mitem_current.3menu.gz
.. installing alias set_current_item.3menu.gz
.. installing alias set_top_row.3menu.gz
.. installing alias top_row.3menu.gz
installing /home/yulia/install/share/man/man3/menu_name.3menu.gz
.. installing alias item_description.3menu.gz
.. installing alias item_name.3menu.gz
installing /home/yulia/install/share/man/man3/menu_new.3menu.gz
.. installing alias free_item.3menu.gz
.. installing alias new_item.3menu.gz
installing /home/yulia/install/share/man/man3/menu_opts.3menu.gz
.. installing alias item_opts.3menu.gz
.. installing alias item_opts_off.3menu.gz
.. installing alias item_opts_on.3menu.gz
.. installing alias set_item_opts.3menu.gz
installing /home/yulia/install/share/man/man3/menu_userptr.3menu.gz
.. installing alias item_userptr.3menu.gz
.. installing alias set_item_userptr.3menu.gz
installing /home/yulia/install/share/man/man3/menu_value.3menu.gz
.. installing alias item_value.3menu.gz
.. installing alias set_item_value.3menu.gz
installing /home/yulia/install/share/man/man3/menu_visible.3menu.gz
.. installing alias item_visible.3menu.gz
installing /home/yulia/install/share/man/man3/ncurses.3ncurses.gz
.. installing alias curses.3ncurses.gz
installing /home/yulia/install/share/man/man1/ncursesw6-config.1.gz
installing /home/yulia/install/share/man/man3/new_pair.3ncurses.gz
.. installing alias alloc_pair.3ncurses.gz
.. installing alias find_pair.3ncurses.gz
.. installing alias free_pair.3ncurses.gz
installing /home/yulia/install/share/man/man3/panel.3ncurses.gz
.. installing alias bottom_panel.3ncurses.gz
.. installing alias ceiling_panel.3ncurses.gz
.. installing alias del_panel.3ncurses.gz
.. installing alias ground_panel.3ncurses.gz
.. installing alias hide_panel.3ncurses.gz
.. installing alias move_panel.3ncurses.gz
.. installing alias new_panel.3ncurses.gz
.. installing alias panel_above.3ncurses.gz
.. installing alias panel_below.3ncurses.gz
.. installing alias panel_hidden.3ncurses.gz
.. installing alias panel_userptr.3ncurses.gz
.. installing alias panel_window.3ncurses.gz
.. installing alias replace_panel.3ncurses.gz
.. installing alias set_panel_userptr.3ncurses.gz
.. installing alias show_panel.3ncurses.gz
.. installing alias top_panel.3ncurses.gz
.. installing alias update_panels.3ncurses.gz
installing /home/yulia/install/share/man/man3/resizeterm.3ncurses.gz
.. installing alias is_term_resized.3ncurses.gz
.. installing alias resize_term.3ncurses.gz
installing /home/yulia/install/share/man/man5/scr_dump.5.gz
installing /home/yulia/install/share/man/man1/tabs.1.gz
installing /home/yulia/install/share/man/man5/term.5.gz
installing /home/yulia/install/share/man/man7/term.7.gz
installing /home/yulia/install/share/man/man3/terminfo_variables.3ncurses.gz
.. installing alias acs_map.3ncurses.gz
.. installing alias boolcodes.3ncurses.gz
.. installing alias boolfnames.3ncurses.gz
.. installing alias boolnames.3ncurses.gz
.. installing alias cur_term.3ncurses.gz
.. installing alias numcodes.3ncurses.gz
.. installing alias numfnames.3ncurses.gz
.. installing alias numnames.3ncurses.gz
.. installing alias SP.3ncurses.gz
.. installing alias strcodes.3ncurses.gz
.. installing alias strfnames.3ncurses.gz
.. installing alias strnames.3ncurses.gz
.. installing alias ttytype.3ncurses.gz
installing /home/yulia/install/share/man/man5/terminfo.5.gz
installing /home/yulia/install/share/man/man1/tic.1.gz
installing /home/yulia/install/share/man/man1/toe.1.gz
installing /home/yulia/install/share/man/man1/tput.1.gz
installing /home/yulia/install/share/man/man1/tset.1.gz
.. installing alias reset.1.gz
installing /home/yulia/install/share/man/man5/user_caps.5.gz
installing /home/yulia/install/share/man/man3/wresize.3ncurses.gz
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/man»
( cd include && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/include»
mkdir -p /home/yulia/install/include/ncursesw
installing curses.h in /home/yulia/install/include/ncursesw
installing unctrl.h in /home/yulia/install/include/ncursesw
installing ncurses_dll.h in /home/yulia/install/include/ncursesw
installing term.h in /home/yulia/install/include/ncursesw
installing termcap.h in /home/yulia/install/include/ncursesw
installing ./term_entry.h in /home/yulia/install/include/ncursesw
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/include»
( cd ncurses && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/ncurses»
mkdir -p /home/yulia/install/lib
installing ../lib/libncursesw.a as /home/yulia/install/lib/libncursesw.a
/usr/bin/install -c -m 644 ../lib/libncursesw.a /home/yulia/install/lib/libncursesw.a
installing ../lib/libncursesw_g.a as /home/yulia/install/lib/libncursesw_g.a
/usr/bin/install -c -m 644 ../lib/libncursesw_g.a /home/yulia/install/lib/libncursesw_g.a
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/ncurses»
( cd progs && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/progs»
mkdir -p /home/yulia/install/bin
/usr/bin/install -c -s tic     /home/yulia/install/bin/`echo tic|       sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
/usr/bin/install -c -s toe     /home/yulia/install/bin/`echo toe|       sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
linking infotocap to tic
( cd /home/yulia/install/bin && ln -s -f `echo tic|       sed 's/$//'|sed 's,x,x,'|sed 's/$//'` `echo infotocap| sed 's/$//'|sed 's,x,x,'|sed 's/$//'` )
linking captoinfo to tic
( cd /home/yulia/install/bin && ln -s -f `echo tic|       sed 's/$//'|sed 's,x,x,'|sed 's/$//'` `echo captoinfo| sed 's/$//'|sed 's,x,x,'|sed 's/$//'` )
/usr/bin/install -c -s infocmp /home/yulia/install/bin/`echo infocmp|   sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
/usr/bin/install -c -s clear   /home/yulia/install/bin/`echo clear|     sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
/usr/bin/install -c -s tabs    /home/yulia/install/bin/`echo tabs|      sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
/usr/bin/install -c -s tput    /home/yulia/install/bin/`echo tput|      sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
/usr/bin/install -c -s tset    /home/yulia/install/bin/`echo tset|      sed 's/$//'|sed 's,x,x,'|sed 's/$//'`
linking reset to tset
( cd /home/yulia/install/bin && ln -s -f `echo tset|      sed 's/$//'|sed 's,x,x,'|sed 's/$//'` `echo reset|     sed 's/$//'|sed 's,x,x,'|sed 's/$//'` )
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/progs»
( cd panel && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/panel»
installing ../lib/libpanelw.a as /home/yulia/install/lib/libpanelw.a
/usr/bin/install -c -m 644 ../lib/libpanelw.a /home/yulia/install/lib/libpanelw.a
installing ../lib/libpanelw_g.a as /home/yulia/install/lib/libpanelw_g.a
/usr/bin/install -c -m 644 ../lib/libpanelw_g.a /home/yulia/install/lib/libpanelw_g.a
installing ./panel.h in /home/yulia/install/include/ncursesw
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/panel»
( cd menu && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/menu»
installing ../lib/libmenuw.a as /home/yulia/install/lib/libmenuw.a
/usr/bin/install -c -m 644 ../lib/libmenuw.a /home/yulia/install/lib/libmenuw.a
installing ../lib/libmenuw_g.a as /home/yulia/install/lib/libmenuw_g.a
/usr/bin/install -c -m 644 ../lib/libmenuw_g.a /home/yulia/install/lib/libmenuw_g.a
installing ./eti.h in /home/yulia/install/include/ncursesw
installing ./menu.h in /home/yulia/install/include/ncursesw
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/menu»
( cd form && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/form»
installing ../lib/libformw.a as /home/yulia/install/lib/libformw.a
/usr/bin/install -c -m 644 ../lib/libformw.a /home/yulia/install/lib/libformw.a
installing ../lib/libformw_g.a as /home/yulia/install/lib/libformw_g.a
/usr/bin/install -c -m 644 ../lib/libformw_g.a /home/yulia/install/lib/libformw_g.a
installing ./form.h in /home/yulia/install/include/ncursesw
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/form»
( cd test && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/test»
make[1]: Цель «install» не требует выполнения команд.
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/test»
( cd misc && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/misc»
mkdir -p /home/yulia/install/share/tabset
INSTALL_PREFIX=/home/yulia/install \
TICDIR=/home/yulia/install/share/terminfo \
BINDIR=/home/yulia/install/bin \
tic_source=terminfo.tmp \
/bin/sh ./run_tic.sh
** Building terminfo database, please wait...
Running tic to install /home/yulia/install/share/terminfo ...

	You may see messages regarding extended capabilities, e.g., AX.
	These are extended terminal capabilities which are compiled
	using
		tic -x
	If you have ncurses 4.2 applications, you should read the INSTALL
	document, and install the terminfo without the -x option.

ncurses 6.6.20251230
1861 entries written to /home/yulia/install/share/terminfo
** built new /home/yulia/install/share/terminfo
** assuming we can make symbolic links to a directory
** sym-linked /home/yulia/install/lib/terminfo for compatibility
installing std
installing stdcrt
installing vt100
installing vt300
finished install.data
/usr/bin/install -c ncurses-config /home/yulia/install/bin/ncursesw6-config
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/misc»
( cd c++ && make DESTDIR="" RPATH_LIST="/home/yulia/install/lib" install )
make[1]: вход в каталог «/home/yulia/tmp/ncurses-6.6/c++»
installing ../lib/libncurses++w.a as /home/yulia/install/lib/libncurses++w.a
/usr/bin/install -c -m 644 ../lib/libncurses++w.a /home/yulia/install/lib/libncurses++w.a
installing ../lib/libncurses++w_g.a as /home/yulia/install/lib/libncurses++w_g.a
/usr/bin/install -c -m 644 ../lib/libncurses++w_g.a /home/yulia/install/lib/libncurses++w_g.a
installing ./cursesapp.h in /home/yulia/install/include/ncursesw
installing ./cursesf.h in /home/yulia/install/include/ncursesw
installing ./cursesm.h in /home/yulia/install/include/ncursesw
installing ./cursesp.h in /home/yulia/install/include/ncursesw
installing ./cursesw.h in /home/yulia/install/include/ncursesw
installing ./cursslk.h in /home/yulia/install/include/ncursesw
installing etip.h in /home/yulia/install/include/ncursesw
make[1]: выход из каталога «/home/yulia/tmp/ncurses-6.6/c++»

$ cd ..
```


```sh
$ wget https://github.com/tmux/tmux/releases/download/2.5/tmux-2.5.tar.gz
--2026-05-20 14:07:12--  https://github.com/tmux/tmux/releases/download/2.5/tmux-2.5.tar.gz
Распознаётся github.com (github.com)… 140.82.121.4
Подключение к github.com (github.com)|140.82.121.4|:443... соединение установлено.
HTTP-запрос отправлен. Ожидание ответа… 302 Found
Адрес: https://release-assets.githubusercontent.com/github-production-release-asset/36836475/2c975d56-4447-11e7-9b0d-546f71b509fc?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-20T11%3A54%3A32Z&rscd=attachment%3B+filename%3Dtmux-2.5.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-20T10%3A54%3A01Z&ske=2026-05-20T11%3A54%3A32Z&sks=b&skv=2018-11-09&sig=ZrbcF6%2FO0t9%2FEsYlU1SN0yQrh1EjYDFX0vwrjXB9ef8%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc3OTI3NTUzNCwibmJmIjoxNzc5Mjc1MjM0LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.lfuCM2p1mg1hAtJu5gOEU0ptnsk2GeHorYjKsdcQlgY&response-content-disposition=attachment%3B%20filename%3Dtmux-2.5.tar.gz&response-content-type=application%2Foctet-stream [переход]
--2026-05-20 14:07:14--  https://release-assets.githubusercontent.com/github-production-release-asset/36836475/2c975d56-4447-11e7-9b0d-546f71b509fc?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-05-20T11%3A54%3A32Z&rscd=attachment%3B+filename%3Dtmux-2.5.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-05-20T10%3A54%3A01Z&ske=2026-05-20T11%3A54%3A32Z&sks=b&skv=2018-11-09&sig=ZrbcF6%2FO0t9%2FEsYlU1SN0yQrh1EjYDFX0vwrjXB9ef8%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc3OTI3NTUzNCwibmJmIjoxNzc5Mjc1MjM0LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.lfuCM2p1mg1hAtJu5gOEU0ptnsk2GeHorYjKsdcQlgY&response-content-disposition=attachment%3B%20filename%3Dtmux-2.5.tar.gz&response-content-type=application%2Foctet-stream
Распознаётся release-assets.githubusercontent.com (release-assets.githubusercontent.com)… 185.199.110.133, 185.199.111.133, 185.199.109.133, ...
Подключение к release-assets.githubusercontent.com (release-assets.githubusercontent.com)|185.199.110.133|:443... соединение установлено.
HTTP-запрос отправлен. Ожидание ответа… 200 OK
Длина: 475717 (465K) [application/octet-stream]
Сохранение в: «tmux-2.5.tar.gz»

tmux-2.5.tar.gz     100%[===================>] 464,57K   222KB/s    за 2,1s    

2026-05-20 14:07:16 (222 KB/s) - «tmux-2.5.tar.gz» сохранён [475717/475717]

$ tar -xvzf tmux-2.5.tar.gz
tmux-2.5/
tmux-2.5/compat/
tmux-2.5/compat/asprintf.c
tmux-2.5/compat/base64.c
tmux-2.5/compat/cfmakeraw.c
tmux-2.5/compat/closefrom.c
tmux-2.5/compat/daemon.c
tmux-2.5/compat/err.c
tmux-2.5/compat/explicit_bzero.c
tmux-2.5/compat/fdforkpty.c
tmux-2.5/compat/fgetln.c
tmux-2.5/compat/fparseln.c
tmux-2.5/compat/freezero.c
tmux-2.5/compat/getdtablecount.c
tmux-2.5/compat/getopt.c
tmux-2.5/compat/getprogname.c
tmux-2.5/compat/imsg-buffer.c
tmux-2.5/compat/imsg.c
tmux-2.5/compat/reallocarray.c
tmux-2.5/compat/recallocarray.c
tmux-2.5/compat/setenv.c
tmux-2.5/compat/setproctitle.c
tmux-2.5/compat/strcasestr.c
tmux-2.5/compat/strlcat.c
tmux-2.5/compat/unvis.c
tmux-2.5/compat/strlcpy.c
tmux-2.5/compat/strndup.c
tmux-2.5/compat/strnlen.c
tmux-2.5/compat/strsep.c
tmux-2.5/compat/strtonum.c
tmux-2.5/compat/vis.c
tmux-2.5/compat/bitstring.h
tmux-2.5/compat/forkpty-aix.c
tmux-2.5/compat/forkpty-hpux.c
tmux-2.5/compat/forkpty-sunos.c
tmux-2.5/compat/imsg.h
tmux-2.5/compat/queue.h
tmux-2.5/compat/tree.h
tmux-2.5/compat/utf8proc.c
tmux-2.5/compat/vis.h
tmux-2.5/etc/
tmux-2.5/etc/compile
tmux-2.5/etc/config.guess
tmux-2.5/etc/config.sub
tmux-2.5/etc/depcomp
tmux-2.5/etc/install-sh
tmux-2.5/etc/missing
tmux-2.5/Makefile.am
tmux-2.5/configure
tmux-2.5/configure.ac
tmux-2.5/aclocal.m4
tmux-2.5/Makefile.in
tmux-2.5/COPYING
tmux-2.5/README
tmux-2.5/TODO
tmux-2.5/alerts.c
tmux-2.5/arguments.c
tmux-2.5/attributes.c
tmux-2.5/cfg.c
tmux-2.5/client.c
tmux-2.5/cmd-attach-session.c
tmux-2.5/cmd-bind-key.c
tmux-2.5/cmd-break-pane.c
tmux-2.5/cmd-capture-pane.c
tmux-2.5/cmd-choose-buffer.c
tmux-2.5/cmd-choose-client.c
tmux-2.5/cmd-choose-tree.c
tmux-2.5/FAQ
tmux-2.5/cmd-command-prompt.c
tmux-2.5/cmd-confirm-before.c
tmux-2.5/cmd-copy-mode.c
tmux-2.5/cmd-detach-client.c
tmux-2.5/cmd-display-message.c
tmux-2.5/cmd-display-panes.c
tmux-2.5/cmd-find-window.c
tmux-2.5/cmd-find.c
tmux-2.5/cmd-if-shell.c
tmux-2.5/cmd-join-pane.c
tmux-2.5/cmd-kill-pane.c
tmux-2.5/cmd-kill-server.c
tmux-2.5/cmd-kill-session.c
tmux-2.5/cmd-kill-window.c
tmux-2.5/cmd-list-buffers.c
tmux-2.5/cmd-list-clients.c
tmux-2.5/cmd-list-keys.c
tmux-2.5/cmd-list-panes.c
tmux-2.5/cmd-list.c
tmux-2.5/cmd-list-sessions.c
tmux-2.5/cmd-list-windows.c
tmux-2.5/cmd-load-buffer.c
tmux-2.5/cmd-lock-server.c
tmux-2.5/cmd-move-window.c
tmux-2.5/cmd-new-session.c
tmux-2.5/cmd-new-window.c
tmux-2.5/cmd-paste-buffer.c
tmux-2.5/cmd-pipe-pane.c
tmux-2.5/cmd-queue.c
tmux-2.5/cmd-refresh-client.c
tmux-2.5/cmd-rename-session.c
tmux-2.5/cmd-rename-window.c
tmux-2.5/cmd-resize-pane.c
tmux-2.5/cmd-respawn-pane.c
tmux-2.5/cmd-respawn-window.c
tmux-2.5/cmd-rotate-window.c
tmux-2.5/cmd-run-shell.c
tmux-2.5/cmd-save-buffer.c
tmux-2.5/cmd-select-layout.c
tmux-2.5/cmd-select-pane.c
tmux-2.5/cmd-select-window.c
tmux-2.5/cmd-send-keys.c
tmux-2.5/cmd-set-buffer.c
tmux-2.5/cmd-set-environment.c
tmux-2.5/cmd-set-hook.c
tmux-2.5/cmd-set-option.c
tmux-2.5/cmd-show-environment.c
tmux-2.5/cmd-show-messages.c
tmux-2.5/cmd-show-options.c
tmux-2.5/cmd-source-file.c
tmux-2.5/cmd-split-window.c
tmux-2.5/cmd-string.c
tmux-2.5/cmd-swap-pane.c
tmux-2.5/cmd-swap-window.c
tmux-2.5/cmd-switch-client.c
tmux-2.5/cmd.c
tmux-2.5/cmd-unbind-key.c
tmux-2.5/cmd-wait-for.c
tmux-2.5/colour.c
tmux-2.5/compat.h
tmux-2.5/control-notify.c
tmux-2.5/control.c
tmux-2.5/environ.c
tmux-2.5/format.c
tmux-2.5/grid-view.c
tmux-2.5/grid.c
tmux-2.5/hooks.c
tmux-2.5/input-keys.c
tmux-2.5/input.c
tmux-2.5/job.c
tmux-2.5/key-bindings.c
tmux-2.5/key-string.c
tmux-2.5/layout-custom.c
tmux-2.5/layout-set.c
tmux-2.5/layout.c
tmux-2.5/log.c
tmux-2.5/names.c
tmux-2.5/notify.c
tmux-2.5/options-table.c
tmux-2.5/options.c
tmux-2.5/paste.c
tmux-2.5/proc.c
tmux-2.5/resize.c
tmux-2.5/screen-redraw.c
tmux-2.5/screen-write.c
tmux-2.5/screen.c
tmux-2.5/server-client.c
tmux-2.5/server-fn.c
tmux-2.5/server.c
tmux-2.5/session.c
tmux-2.5/signal.c
tmux-2.5/status.c
tmux-2.5/style.c
tmux-2.5/tmux.c
tmux-2.5/tmux.h
tmux-2.5/tty-acs.c
tmux-2.5/tty-keys.c
tmux-2.5/tty-term.c
tmux-2.5/tty.c
tmux-2.5/utf8.c
tmux-2.5/window-choose.c
tmux-2.5/window-clock.c
tmux-2.5/window-copy.c
tmux-2.5/window.c
tmux-2.5/xmalloc.c
tmux-2.5/CHANGES
tmux-2.5/xmalloc.h
tmux-2.5/xterm-keys.c
tmux-2.5/example_tmux.conf
tmux-2.5/osdep-aix.c
tmux-2.5/osdep-cygwin.c
tmux-2.5/osdep-darwin.c
tmux-2.5/osdep-dragonfly.c
tmux-2.5/osdep-freebsd.c
tmux-2.5/osdep-hpux.c
tmux-2.5/osdep-linux.c
tmux-2.5/osdep-netbsd.c
tmux-2.5/osdep-openbsd.c
tmux-2.5/osdep-sunos.c
tmux-2.5/osdep-unknown.c
tmux-2.5/mdoc2man.awk
tmux-2.5/tmux.1

$ cd tmux-2.5
$ ./configure --prefix=${HOME_PREFIX} CFLAGS="-I${HOME_PREFIX}/include -I${HOME_PREFIX}/include/ncurses" LDFLAGS="-L${HOME_PREFIX}/lib"
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking build system type... x86_64-pc-linux-gnu
checking host system type... x86_64-pc-linux-gnu
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables... 
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking whether gcc understands -c and -o together... yes
checking for style of include used by make... GNU
checking dependency style of gcc... gcc3
checking for gcc option to accept ISO C99... none needed
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /usr/bin/grep
checking for egrep... /usr/bin/grep -E
checking for pkg-config... /usr/bin/pkg-config
checking pkg-config is at least version 0.9.0... yes
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking minix/config.h usability... no
checking minix/config.h presence... no
checking for minix/config.h... no
checking whether it is safe to define __EXTENSIONS__... yes
checking bitstring.h usability... no
checking bitstring.h presence... no
checking for bitstring.h... no
checking dirent.h usability... yes
checking dirent.h presence... yes
checking for dirent.h... yes
checking fcntl.h usability... yes
checking fcntl.h presence... yes
checking for fcntl.h... yes
checking for inttypes.h... (cached) yes
checking libutil.h usability... no
checking libutil.h presence... no
checking for libutil.h... no
checking ndir.h usability... no
checking ndir.h presence... no
checking for ndir.h... no
checking paths.h usability... yes
checking paths.h presence... yes
checking for paths.h... yes
checking pty.h usability... yes
checking pty.h presence... yes
checking for pty.h... yes
checking for stdint.h... (cached) yes
checking sys/dir.h usability... yes
checking sys/dir.h presence... yes
checking for sys/dir.h... yes
checking sys/ndir.h usability... no
checking sys/ndir.h presence... no
checking for sys/ndir.h... no
checking sys/tree.h usability... no
checking sys/tree.h presence... no
checking for sys/tree.h... no
checking util.h usability... no
checking util.h presence... no
checking for util.h... no
checking for library containing flock... none required
checking for dirfd... yes
checking for flock... yes
checking for prctl... yes
checking for sysconf... yes
checking for asprintf... yes
checking for cfmakeraw... yes
checking for closefrom... yes
checking for explicit_bzero... yes
checking for fgetln... no
checking for fparseln... no
checking for freezero... no
checking for getdtablecount... no
checking for getprogname... no
checking for recallocarray... no
checking for reallocarray... yes
checking for setenv... yes
checking for setproctitle... no
checking for strcasestr... yes
checking for strlcat... yes
checking for strlcpy... yes
checking for strndup... yes
checking for strsep... yes
checking for strtonum... no
checking for working strnlen... yes
checking for library containing clock_gettime... none required
checking for LIBEVENT... yes
checking event.h usability... yes
checking event.h presence... yes
checking for event.h... yes
checking for LIBTINFO... yes
checking for b64_ntop... no
checking for b64_ntop with -lresolv... yes
checking for library containing inet_ntoa... none required
checking for library containing socket... none required
checking for socket in -lxnet... no
checking for CMSG_DATA... yes
checking for err... yes
checking for errx... yes
checking for warn... yes
checking for warnx... yes
checking err.h usability... yes
checking err.h presence... yes
checking for err.h... yes
checking for library containing imsg_init... no
checking for daemon... yes
checking whether daemon is declared... yes
checking for stravis... no
checking for getopt... yes
checking if getopt is suitable... no
checking for library containing fdforkpty... no
checking for library containing forkpty... none required
checking whether TAILQ_CONCAT is declared... yes
checking whether TAILQ_PREV is declared... yes
checking whether TAILQ_REPLACE is declared... no
checking for __progname... yes
checking for program_invocation_short_name... yes
checking whether PR_SET_NAME is declared... yes
checking whether F_CLOSEM is declared... no
checking for /proc/$$... yes
checking platform... linux
checking that generated files are newer than configure... done
configure: creating ./config.status
config.status: creating Makefile
config.status: executing depfiles commands

$ make && make install
gcc -std=gnu99 -O2   -I/home/yulia/install/include -I/home/yulia/install/include/ncurses  -L/home/yulia/install/lib -o tmux alerts.o arguments.o attributes.o cfg.o client.o cmd-attach-session.o cmd-bind-key.o cmd-break-pane.o cmd-capture-pane.o cmd-choose-buffer.o cmd-choose-client.o cmd-choose-tree.o cmd-command-prompt.o cmd-confirm-before.o cmd-copy-mode.o cmd-detach-client.o cmd-display-message.o cmd-display-panes.o cmd-find-window.o cmd-find.o cmd-if-shell.o cmd-join-pane.o cmd-kill-pane.o cmd-kill-server.o cmd-kill-session.o cmd-kill-window.o cmd-list-buffers.o cmd-list-clients.o cmd-list-keys.o cmd-list-panes.o cmd-list-sessions.o cmd-list-windows.o cmd-list.o cmd-load-buffer.o cmd-lock-server.o cmd-move-window.o cmd-new-session.o cmd-new-window.o cmd-paste-buffer.o cmd-pipe-pane.o cmd-queue.o cmd-refresh-client.o cmd-rename-session.o cmd-rename-window.o cmd-resize-pane.o cmd-respawn-pane.o cmd-respawn-window.o cmd-rotate-window.o cmd-run-shell.o cmd-save-buffer.o cmd-select-layout.o cmd-select-pane.o cmd-select-window.o cmd-send-keys.o cmd-set-buffer.o cmd-set-environment.o cmd-set-hook.o cmd-set-option.o cmd-show-environment.o cmd-show-messages.o cmd-show-options.o cmd-source-file.o cmd-split-window.o cmd-string.o cmd-swap-pane.o cmd-swap-window.o cmd-switch-client.o cmd-unbind-key.o cmd-wait-for.o cmd.o colour.o control-notify.o control.o environ.o format.o grid-view.o grid.o hooks.o input-keys.o input.o job.o key-bindings.o key-string.o layout-custom.o layout-set.o layout.o log.o names.o notify.o options-table.o options.o paste.o proc.o resize.o screen-redraw.o screen-write.o screen.o server-client.o server-fn.o server.o session.o signal.o status.o style.o tmux.o tty-acs.o tty-keys.o tty-term.o tty.o utf8.o window-choose.o window-clock.o window-copy.o window.o xmalloc.o xterm-keys.o osdep-linux.o   compat/fgetln.o compat/fparseln.o compat/freezero.o compat/getdtablecount.o compat/getprogname.o compat/recallocarray.o compat/setproctitle.o compat/strtonum.o compat/imsg.o compat/imsg-buffer.o compat/vis.o compat/unvis.o compat/getopt.o compat/fdforkpty.o -ltinfo  -levent   -lresolv
make[1]: вход в каталог «/home/yulia/tmp/tmux-2.5»
 /usr/bin/mkdir -p '/home/yulia/install/bin'
  /usr/bin/install -c tmux '/home/yulia/install/bin'
make  install-exec-hook
make[2]: вход в каталог «/home/yulia/tmp/tmux-2.5»
if test xmdoc = xmdoc; then \
	sed -e "s|@SYSCONFDIR@|/etc|g" ./tmux.1 \
		>./tmux.1.mdoc; \
else \
	sed -e "s|@SYSCONFDIR@|/etc|g" ./tmux.1| \
		gawk -f./mdoc2man.awk >./tmux.1.man; \
fi
/usr/bin/mkdir -p /home/yulia/install/share/man/man1
/usr/bin/install -c -m 644 ./tmux.1.mdoc \
	/home/yulia/install/share/man/man1/tmux.1
make[2]: выход из каталога «/home/yulia/tmp/tmux-2.5»
make[1]: Цель «install-data-am» не требует выполнения команд.
make[1]: выход из каталога «/home/yulia/tmp/tmux-2.5»

$ cd ..
```

```sh
$ wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-amd64.zip
$ unizp ngrok-stable-linux-amd64.zip
Archive:  ngrok-stable-linux-amd64.zip
  inflating: ngrok                   

$ mv ngrok ${HOME_PREFIX}/bin
```

```sh
$ export LD_LIBRARY_PATH=${HOME_PREFIX}/lib
$ export PATH="${HOME_PREFIX}/bin:${PATH}"
$ tmux
```

```sh
$ cd ~
$ rm -rf tmp install
```
```sh
$ tmux new -s session_with_group
```

```sh
# Alisa:
$ open https://ngrok.com/signup
$ export NGROK_TOKEN=<токен>
$ ngrok authtoken ${NGROK_TOKEN}
$ ngrok tcp 22
<порт_ngrok_сервера>
```

```sh
# Bob:
$ ssh ${USERNAME}@0.tcp.ngrok.io -p 8876
<пароль_от_учетной_записи>
$ tmux a -t session_with_group
$ <C-B>"
```
