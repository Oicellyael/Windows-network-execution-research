
##  Overview

Software is a technical research project focused on deep Windows platform engineering. It explores advanced concepts in:

- **Manual module loading** and export resolution via hashing
- **Indirect syscall bridging** between native C++ and managed .NET runtimes
- **Runtime memory protection manipulation** using native NT APIs
- **Cross-language interop patterns** without traditional P/Invoke overhead
- **Network discovery primitives** using low-level Windows networking APIs

##  Key Engineering Concepts Demonstrated

###  Native Loader Architecture (Stage 0)
- Manual resolution of `ntdll.dll` exports using compile-time hashing (no `GetProcAddress`)
- Dynamic extraction of syscall numbers (`SSN`) from `Nt*` function stubs
- Indirect syscall invocation to minimize API surface visibility
- `UNICODE_STRING` preparation and `LdrLoadDll` usage for controlled module loading

###  Syscall Bridge Pattern
- Structured data marshaling between unmanaged C++ and managed C# via `SYSCALL_BRIDGE`
- Delegate-based function pointer wrapping for `NtAllocateVirtualMemory`, `NtWriteVirtualMemory`, etc.
- Thread-safe initialization sequence with manual synchronization primitives

###  Runtime Instrumentation & Memory Management
- Controlled modification of memory protection flags via `NtProtectVirtualMemory`
- In-place code patching for runtime behavior modification (research use only)
- Safe restoration of original memory attributes post-operation

###  Managed Core Integration
- Native AOT-compatible entry point (`[UnmanagedCallersOnly]`)
- Mutex-based single-instance coordination
- Asynchronous target processing pipeline with event signaling
- IPv4 address parsing and network neighbor table enumeration via `iphlpapi.dll`

###  Network Layer Research
- Asynchronous ARP probing for local subnet discovery
- `MIB_IPNET_TABLE2` parsing for reachable host enumeration
- Thread-pooled network operations with detached worker threads

##  Technical Stack

| Component | Technology |
|-----------|-----------|
| Native Loader | C++17, Windows API, Inline Assembly (syscall stubs) |
| Managed Core | C# 10, .NET 6+, Native AOT, `System.Runtime.InteropServices` |
| Build System | CMake / MSVC (native), `dotnet publish -r win-x64 --native` (managed) |
| Target Platform | Windows 10/11 x64 (tested on 22H2+) |

## Research Disclaimer

This repository is intended for educational and research purposes only. It explores the concepts of software instrumentation, hardware-software synchronization, and real-time data visualization.
