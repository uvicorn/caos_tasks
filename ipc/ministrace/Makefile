CC ?= cc
CFLAGS ?= -O2 -Wall -Wextra

.PHONY: all clean

all: ministrace

ministrace: main.c syscalls.h
	$(CC) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $@ $< $(LDLIBS)

clean:
	$(RM) ministrace
