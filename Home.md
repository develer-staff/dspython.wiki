# Introduction

This work introduces a concrete way to expose Nintendo DS hardware to [Python](http://www.python.org/); it uses the [Pyrex](http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/) extension language to produce valid [libdns](http://www.devkitpro.org/) wrappers in form of Python modules. It has been built upon the [original port](http://www.disinterest.org/NDS/Python25.html) of Stackless Python 2.5 port to Nintendo DS, by Richard Tew. It has been updated by Liu Zhenhai to build with the latest version of the toolchain.

Some sections of libnds have been wrapped, including framebuffer access, touchscreen reading, console emulation, irq handling and 3D functions.

Also see [[Project History]] for a summary of the changes before the project went under git.

## Installation

 1. Download [dspyenv.zip](https://www.dropbox.com/s/qzkdg1abpnpr52h/dspyenv.zip?dl=0): this archive contains the complete environment required to run Python programs on the Nintendo DS;
 2. Unpack `dspyenv.zip`, and copy the contents of the resulting `dspyenv` directory to the root of your homebrew storage; ensure that both `NDSPython.nds` and the `python/` directory are at the root of your homebrew storage;
 3. Start your Nintendo DS and run `NDSPython.nds`: the file `main.py` located in the `python/` directory will be automatically launched.

## Example scripts

While you wait for a tutorial, please check out these example scripts.  To execute them, just save one of them as `/python/main.py` on your homebrew storage device, and execute `/NDSPython.nds`.

 * 3D drawing (3D, touchscreen reading) - [main_3d.py](https://github.com/develersrl/dspython/blob/master/NDSPython/nitrofiles/main_3d.py)
 * Paint (writing to framebuffer, touchscreen reading) - [main_draw.py](https://github.com/develersrl/dspython/blob/master/NDSPython/nitrofiles/main_draw.py)
 * Showpic (load binary as image, D-pad reading) - [main_showpic.py](https://github.com/develersrl/dspython/blob/master/NDSPython/nitrofiles/main_showpic.py)
 * Stopwatch (timer handling) - [main_stopwatch.py](https://github.com/develersrl/dspython/blob/master/NDSPython/nitrofiles/main_stopwatch.py)
 * Crush (simple game using 3D and touchscreen) - [main_crush.py](https://github.com/develersrl/dspython/blob/master/NDSPython/nitrofiles/main_crush.py)

## Downloads

 * Slides used during the talk at !PyCon Uno 2007 (Italian only!) - [PyCon-DS.pdf](https://www.dropbox.com/s/ucskncu5pal05zt/PyCon-DS.pdf?dl=0)
 * Sources: checkout then build, following the [README](https://github.com/develersrl/dspython)

## Contact

Lorenzo Mancini
lmancini@develer.com