CC ?= cc
CFLAGS ?= -O2 -Wall -Wextra

.PHONY: all clean

all: timeout

timeout: main.c
	$(CC) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $@ $< $(LDLIBS)

clean:
	$(RM) timeout
