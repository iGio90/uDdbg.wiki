## breakpoint

### b, bkp, break

break the emulation at specific address

`break 0x10000`

`bkp 0x10000`

---

## configs

print the list of available configs

---

## continue

### c

start / resume the emulation

---

## delete

### d

remove a breakpoint at the given address

`delete 0x10000`

`d 0x10000`

---

## disassemble

### dis, disasm

disassemble an input buffer in hex format

`disassemble 00BF`

`disasm 00BF`

---

## executors

### e, ex, exec

if you are familiar with GDB, the executors are something very similar to ```commands``` for the GNU debugger. they basically allows you to avoid cyclic and redundant tasks. Here is a very quick example of an executor to give you a better idea:

```$> ex new
executor name: sample_executor
creating executor 0. add 1 command per line. type "end" to save
memory map 0x10000 128
registers write r0 0xFF
r w r2 0xD34DB33F
load target_library.so 0x50000   
patch add 0x51000 00BF00BF
end
$> ex
----------------------------------------------[ help ]----------------------------------------------
usage: exec [delete|load|new|run|save]
--------------------------------------------[ executors ]--------------------------------------------
  id  name               commands
----  ---------------  ----------
   0  sample_executor           5
$> ex save 0
saved 5 commands into executors/sample_executor
$> ex load sample_executor
mapped 1024 at 0x10000
0xff written into R0
0xd34db33f written into R2
....
```

Note: ```ex save 0``` is going to create a simple text file in path ```$main_root/executors/``` that can be manually edited in case of errors.

