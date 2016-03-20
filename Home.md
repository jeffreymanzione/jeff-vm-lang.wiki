# Jeff's VM

## Goal
The goal of this project is to create a toy VM that is able to execute compiled source code. Right now, that source code is, JL, a language that I have invented that is inspired by C and Python. In addition to the VM, the program also converts JL source to JM object source and JM to JB bytecode. This JB bytecode is what is executed by the VM.

## Example
In order to better explain what this would look like, I have included a small example below. For something beyond hello.jl, see this [other example](https://github.com/jeffreymanzione/jeffvmlang/wiki/Quicksort-Example).

### hello.jl
    import 'lib_src/string.jl'
    
    def main {
        print_str('Hello, world!\n')
    }

### hello.jm
    @main
            push    'Hello, world!'
            call    print_strln
            push    1
            exit

### hello.jb
                                                 op    | type | operand
    03 00 00 00 | 06 00 00 00 | 23 00 00 00    ; pushm | mem  | addr of 'Hello, world!'
    0B 00 00 00 | 02 00 00 00 | 18 00 00 00    ; call  | int  | addr of print_strln
    02 00 00 00 | 02 00 00 00 | 01 00 00 00    ; push  | int  | 1
    01 00 00 00 | 02 00 00 00 | 00 00 00 00    ; exit  | int  |
    ---
    48 65 6C 6C | 6F 2C 20 77 | 6F 72 6C 64    ; 'Hello, world'
    21 00 00 00 | 00 00 00 00 | 00 00 00 00    ; '!\0'