windows internals, binary analysis, and small native tools.

### tools

- [`who-locks`](https://github.com/twifel0/who-locks) - single-binary windows cli to find processes locking a file, directory, or tcp/udp port ([releases](https://github.com/twifel0/who-locks/releases))
- [`pescope`](https://github.com/twifel0/pescope) - local-first browser pe32/pe32+ inspector, shannon entropy map, and hex viewer ([live](https://twifel0.github.io/pescope/))
- [`mem-hunt`](https://github.com/twifel0/mem-hunt) - multi-threaded process memory scanner, pointer pathfinder, and hex repl
- [`hook-scanner`](https://github.com/twifel0/hook-scanner) - user-mode inline/eat hook detector and clean-section restorer
- [`sig-maker`](https://github.com/twifel0/sig-maker) - x86/x64 ida-style signature generator with automatic displacement wildcarding

### libraries (c++17)

- [`hwbp`](https://github.com/twifel0/hwbp) - header-only x64 hardware breakpoint and watchpoint library over windows veh
- [`stack-unwind`](https://github.com/twifel0/stack-unwind) - x64 callstack unwinder and return address validator without `dbghelp.dll`
- [`indirect-syscall`](https://github.com/twifel0/indirect-syscall) - dynamic ssn resolver and indirect syscall invoker with halo's gate fallback
- [`rtti-parser`](https://github.com/twifel0/rtti-parser) - header-only msvc rtti parser and hierarchy walker
- [`pe-parser`](https://github.com/twifel0/pe-parser) - header-only pe32/pe32+ parser with section entropy calculation
- [`vmt-hook`](https://github.com/twifel0/vmt-hook) - raii shadow vtable hook utility
- [`pattern-scan`](https://github.com/twifel0/pattern-scan) - minimal ida-style byte pattern scanner

### stack

`c++17/20` · `x86_64` · `windows internals` · `reverse engineering`
