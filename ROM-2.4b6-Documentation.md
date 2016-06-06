The pages in this section of the Wiki detail how various parts of ROM 2.4 function.

# Obtaining the Source
It's getting harder and harder to find the ROM 2.4 source code these days, but I finally found it at [http://www.mudbytes.net/files/download/126](http://www.mudbytes.net/files/download/126).

Additionally, a copy of the source is available [in this repository.](https://github.com/jhandfield/animated-barnacle/blob/master/Rom24b6.tar.gz). Note that some customizations to the source are required to compile on modern systems, especially on OS X:
* Place the struct definitions above the array definitions that reference them in `tables.h`
* Add `-DNOCRYPT` to the `C_FLAGS` in the `Makefile`
* Adding `#declare unix` near the top of `merc.h` seems to solve a lot of problems - the Makefile had no reason to ever consider OS X as a platform when it was written, so certain macros don't get set at all which cause problems.

# Pages
- [[Logging In & Character Creation]]
- [[Server Ticks]]