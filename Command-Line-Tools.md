### GDB Bridge
Simplistically, the `gdb-bridge` is just a TCP proxy for the [GDB remote serial protocol](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html). It will accept a TCP connection from GDB, and it will translate the commands issued by GDB into operations that can either be completed using direct SDRAM access, or by issuing commands to the UMDK monitor.

The most commonly-used option is `-l`, which specifies the TCP port to listen on:
```console
$ gdb-bridge -l 8000
UMDKv2 Bridge Tool Copyright (C) 2014 Chris McClelland

Waiting for GDB connection on :8000...
```
If you quit a debug session with the CPU still paused at a breakpoint, you can tell it to continue executing from the command-line using the `-c` option.

You should not need to use any other command-line options

### Loader
The `loader` utility can read and write SDRAM, put the MegaDrive in and out of reset, and dump execution trace information.

For example, you can create a 512KiB file containing random data, write it to SDRAM, read it back and compare, all whilst a game is running:
```console
$ dd if=/dev/urandom of=random.bin bs=1024 count=512
512+0 records in
512+0 records out
524288 bytes (524 kB) copied, 0.0609647 s, 8.6 MB/s
$ loader -w random.bin:0xF00000
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Writing SDRAM...
$ loader -r readback.bin:0xF00000:0x80000
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Reading SDRAM...
$ cmp random.bin readback.bin
$ 
```
Note that the address `0xF00000` used in this example is a physical SDRAM address, and is not usually mapped into the MegaDrive's address-space. But you can use `loader` to patch an existing game. For example, with **Sonic 1** running, you can do this to patch the game to give Sonic infinite lives:
```console
$ printf '\x60\x32\x4E\x71' > patch.bin
$ loader -w patch.bin:0x0138A0
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Writing SDRAM...
$ 
```
The `-x` option allows you to put the MegaDrive in reset (`-x 0`), take it out of reset (`-x 1`), or to apply a brief pulse to reset (`-x 2`). The "put in reset" operation is done *before* any SDRAM reads or writes, and the "take out of reset" operation is done *after* any SDRAM reads or writes. So the correct way to load a game and start it running is:
```console
$ loader -w sonic1.bin:0 -x 2
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Putting MD in reset...
Writing SDRAM...
Releasing MD from reset...
$ 
```
Finally, to dump a trace log of the CPU's execution, you use the `-t` option. You can either trace indefinitely (i.e keep tracing until you hit Ctrl-C):
```console
$ loader -t trace.log
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Dumping execution trace to trace.log
...................................................................................^C...
Caught SIGINT, quitting...
$ 
```
...or you can specify how much trace data to save, in 64KiB chunks:
```console
$ loader -t trace.log:10
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Dumping execution trace to trace.log:10
..........
Finished!
$
```

### Log Read
The `logread` utility allows you to get a human-readable version of a trace log:
```console
$ loader -w flashtest.bin:0 -x 2 -t trace.log:1
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Putting MD in reset...
Writing SDRAM...
Releasing MD from reset...
Dumping execution trace to trace.log:1
.
Finished!
$ logread trace.log | grep -v HEARTBEAT | head -16
             6465352 C RD 000000 0000
             6465386 C RD 000002 0000
             6465412 C RD 000004 0000
             6465437 C RD 000006 0008
             6465462 C RD 000008 1039
             6465500 C RD 00000A 00A1
             6465525 C RD 00000C 0001
             6465550 C RD 00000E 0200
             6465588 C RD A10000 E1E1
             6465601 C RD 000010 000F
             6465626 C RD 000012 670A
             6465652 C RD 000014 23FC
             6465702 C RD 000016 5345
             6465727 C RD 000018 4741
             6465753 C RD 00001A 00A1
             6465778 C RD 00001C 4000
$ 
```
The first column gives you a timestamp, which just counts up the number of 48MHz clock-cycles. The second column gives you a `C` for a CPU access or a `D` for a DMA access. The third column is `RD` for a read, `WB` for a 16-bit write, `WH` for an odd-address byte-write, or `WL` for an even-address byte-write. The fourth column is the address being read from or written to, and the fifth column is the data value read or written.

The trace above is from the first few instructions of the `flashtest.bin` file used in the testing process (the code is on the [Internals page](/makestuff/umdkv2/wiki/Internals#spi-controller)). It assembles like this:
```
0000 0000 0000 	    dc.l     0x000000  /* Initial SSP */
0004 0000 0008 	    dc.l     0x000008  /* Initial PC */
              	boot:
0008 1039 00A1 	    move.b   0xA10001, d0
     0001 
000e 0200 000F 	    andi.b   #0x0f, d0
0012 670A      	    beq.s    1f
0014 23FC 5345 	    move.l   #0x53454741, 0xA14000  /* write "SEGA" to TMSS register */
     4741 00A1 
     4000 
```
You can see these instructions being read in and executed in the trace log. For example, the `move.b 0xA10001, d0` instruction assembles to three words, `0x1039`, `0x00A1` & `0x0001`, which are read in on lines 4, 5 & 6 of the trace log.

### Dis68
The `dis68` command is a simple command-line 68000 disassembler. For example, if you set **Sonic 1** running, you can use `loader` to read the game code to a file and disassemble part of it:
```console
$ loader -r temp.bin:0:0x80000
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Reading SDRAM...
$ dis68 temp.bin 0x1387E 10
0x01387E  move.w 0xFFFFF72E, d0
0x013882  addi.w #256, d0
0x013886  cmp.w 12(a0), d0
0x01388A  bcc.w 0x13900
0x01388E  move.w #-56, 18(a0)
0x013894  addq.b #2, 36(a0)
0x013898  clr.b 0xFFFFFE1E
0x01389C  addq.b #1, 0xFFFFFE1C
0x0138A0  subq.b #1, 0xFFFFFE12
0x0138A4  bne.s 0x138D4
$ 
```
If you now apply the infinite lives patch and read back again, you can see exactly what has changed in the code:
```console
$ printf '\x60\x32\x4E\x71' > patch.bin
$ loader -w patch.bin:0x0138A0
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Writing SDRAM...
$ loader -r temp.bin:0:0x80000
UMDKv2 Loader Copyright (C) 2014 Chris McClelland

Reading SDRAM...
$ dis68 temp.bin 0x1387E 11
0x01387E  move.w 0xFFFFF72E, d0
0x013882  addi.w #256, d0
0x013886  cmp.w 12(a0), d0
0x01388A  bcc.w 0x13900
0x01388E  move.w #-56, 18(a0)
0x013894  addq.b #2, 36(a0)
0x013898  clr.b 0xFFFFFE1E
0x01389C  addq.b #1, 0xFFFFFE1C
0x0138A0  bra.s 0x138D4
0x0138A2  nop
0x0138A4  bne.s 0x138D4
$ 
```

### Hackdump
The `hackdump` utility just searches two WRAM-dump files, looking for offsets with specific differences. For example, take a WRAM dump (`mon rd before.bin`) just *before* Sonic gets killed, then take another (`mon rd after.bin`) just *after* he gets killed. You can then search for cases where the value `0x03` has been replaced by `0x02`:
```console
$ hackdump before.bin after.bin 3 2
Candidate: 0x0000FE12
$
```

### Monitor Commands
Within DDD (or GDB itself, for that matter), there are two monitor commands you can run.

Firstly, to get a WRAM dump, use `mon rd <file.bin>`:
```
(gdb) mon rd before.bin
OK, WRAM snapshot saved to before.bin
(gdb)
```
Secondly, to get a trace log of the next `continue` operation, use `mon tr <trace.log>`:
```
(gdb) br *0x000B3E
Breakpoint 3 at 0xb3e
(gdb) mon tr trace.log
OK, a trace of the next execution operation will be saved to trace.log
(gdb) cont
Continuing.

Breakpoint 3, 0x00000b3e in ?? ()
(gdb)
```