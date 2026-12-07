# Cross-build TAK98.EXE (2.1.0) for Windows 98 with MinGW-w64 (i686).
# BEARSSL = path to the BearSSL source tree (headers in $(BEARSSL)/inc); libbearssl98.a is
# BearSSL built with the same CFLAGS plus -DBR_RDRAND=0 -DBR_AES_X86NI=0 -DBR_SSE2=0
# -DBR_USE_WIN32_RAND=0 -DBR_USE_WIN32_TIME=0 (see README.TXT).
CC      = i686-w64-mingw32-gcc
WINDRES = i686-w64-mingw32-windres
BEARSSL ?= ../bearssl
CFLAGS  = -O2 -march=pentium -mtune=pentium2 -mno-sse -mno-mmx -Wall -Wextra -Wno-unused-parameter \
          -Wno-cast-function-type -Wno-sign-compare -Wno-missing-field-initializers \
          -fno-stack-protector -fno-asynchronous-unwind-tables -fno-ident -I$(BEARSSL)/inc
LDFLAGS = -nostdlib -nostartfiles -Wl,-e,_TakEntry@0 -mwindows -s \
          -Wl,--subsystem,windows:4.0 -Wl,--major-os-version,4 -Wl,--minor-os-version,0 \
          -Wl,--major-image-version,2 -Wl,--minor-image-version,10 \
          -Wl,--disable-auto-import -Wl,--disable-runtime-pseudo-reloc
LIBS    = libbearssl98.a -lcomctl32 -lcomdlg32 -lws2_32 -lgdi32 -luser32 -lkernel32 -lmsvcrt -lgcc -lmsvcrt -lkernel32
OBJS    = main.o map.o tiles.o net98.o icons.o pkgs.o channels.o enroll.o enroll98.o alerts98.o route.o roaddl.o route98.o shapes.o diag.o radio98.o conn.o cot.o overlay.o pkg.o zipw.o radio.o util.o stbimg.o ta.o tak98res.o

TAK98.EXE: $(OBJS) libbearssl98.a
	$(CC) $(CFLAGS) -o $@ $(OBJS) $(LDFLAGS) $(LIBS)

%.o: %.c portable.h tak98.h resource.h
	$(CC) $(CFLAGS) -c $< -o $@

stbimg.o: stbimg.c stb_image.h
	$(CC) $(CFLAGS) -w -c stbimg.c -o $@

ta.o: ta.c
	$(CC) $(CFLAGS) -w -c ta.c -o $@

tak98res.o: tak98.rc resource.h art/TAK98.ICO art/LOGO.BMP art/LOGON.BMP
	$(WINDRES) -O coff tak98.rc -o $@

clean:
	rm -f *.o TAK98.EXE
