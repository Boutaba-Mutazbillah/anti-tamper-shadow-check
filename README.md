# anti-tamper shadow check

i wrote this simple proof-of-concept in x86_64 assembly to spot register tampering during debugging. it uses two registers to track the same loop counter and crashes the program on purpose if someone modifies one of them in a debugger.

## how it works

### one

first, i set up `ECX` as the main loop counter and `EDX` as a shadow copy that mirrors the exact same value.

### two

as the loop counts down, it runs normally until `EDX` reaches 400 (`CMP EDX, 400`).

### three

above that point, i check the difference between the shadow register and the main counter (`SUB EAX, ECX`). if someone changes a register value inside a debugger, the numbers will not match.

### four

when the loop finishes (`JECXZ`), i run one last check to make sure `EDX` also reached zero (`CMP EDX, 0`).

### five

if any tampering is spotted, the code jumps to `_tamper_detected`. instead of exiting normally, it triggers a deliberate null pointer dereference to force an immediate segmentation fault (`SIGSEGV`) and derail the debugging session:

    xor eax, eax
    mov ebx, [eax]

## build and run

first, i assemble and link `anti_tempre.asm` on linux using `nasm` and `ld`:

    nasm -f elf64 anti_tempre.asm -o anti_tempre.o
    ld anti_tempre.o -o anti_tempre

then i run it:

    ./anti_tempre
