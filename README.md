
# ⚙️ CPU Emulator with Multi-Threaded Scheduling

This project implements a **CPU emulator** in Python that supports:
- Registers and memory simulation  
- Instruction execution (`mov`, `add`, `sub`, `jmp`, `push`, `pop`, `call`, `ret`, etc.)  
- Condition codes and branching  
- Multiple processes/threads with context switching  
- Timer/interrupt handling  
- Locking primitives (`xchg`, `fetchadd`)  

It can run simple assembly-like programs, emulate multiple threads, and trace execution.

---

## 📂 Files
```

cpu\_emulator.py   # Main CPU + Scheduler implementation
program.s         # Example program in assembly-like syntax

````

---

## 🚀 Usage

Run the CPU emulator:

```bash
python cpu_emulator.py -p program.s -t 2 -i 50 -m 128 -L 1000 -c
````

### 🔧 Options:

* `-s` → Random seed
* `-t` → Number of threads
* `-p` → Program file (assembly-like `.s`)
* `-i` → Interrupt frequency
* `-r` → Randomized interrupts (`--randints`)
* `-a` → Per-thread initial registers (`ax=1:bx=2,cx=3`)
* `-L` → Load address for program
* `-m` → Memory size (KB)
* `-M` → Memory trace (e.g., `20000,20001`)
* `-R` → Register trace (e.g., `ax,bx,cx,dx`)
* `-C` → Trace condition codes
* `-S` → Print performance stats
* `-v` → Verbose mode
* `-c` → Compute mode (actually run vs. just list execution)

---

## 📊 Example Run

```bash
python cpu_emulator.py -p program.s -t 2 -a ax=1,bx=2 -M ax,bx -i 20 -c
```

**Output:**

```
ARG seed 0
ARG numthreads 2
ARG program program.s
ARG interrupt frequency 20
ARG interrupt randomness False
ARG argv ax=1,bx=2
ARG load address 1000
ARG memsize 128
...

Access Trace + Context Switches:
    1000 mov $1, %ax
    1001 add %ax, %bx
------ Interrupt ------
    1002 sub $1, %bx
----- Halt;Switch -----
```

---

## 🖥️ Supported Instructions

* **Data Movement**: `mov`, `push`, `pop`
* **Arithmetic**: `add`, `sub`, `fetchadd`
* **Logic/Conditions**: `test`
* **Control Flow**: `jmp`, `je`, `jne`, `jlt`, `jlte`, `jgt`, `jgte`
* **Procedures**: `call`, `ret`
* **System**: `halt`, `yield`, `nop`
* **Synchronization**: `xchg`, `fetchadd`

---

## 👨‍💻 Author

* Hasan Zarook (2021-CE-58)

---
