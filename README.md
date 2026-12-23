<<<<<<< HEAD
# CPU Scheduling Simulator — Desktop GUI (C++ / Qt 6)

A native Windows/Linux/macOS desktop GUI for an Operating Systems semester project.

## Features
- FCFS, SJF (non-preemptive), SRTF (preemptive), Priority (preemptive and non-preemptive), Round Robin.
- Editable process table; add/remove processes.
- Gantt chart with distinct process colors and CPU idle intervals.
- Completion, turnaround, waiting and response times.
- Average performance metrics and comparison window for all six algorithms.
- Sample input is preloaded.

## Requirements
- Qt 6 with the Widgets module
- C++17 compiler compatible with the Qt kit
- CMake 3.16+
- VS Code with C/C++ and CMake Tools extensions (recommended)

## Build in VS Code
Install Qt 6, CMake, and a compiler. Open this folder in VS Code. Qt and compiler kits must match (e.g. MinGW Qt + MinGW compiler, or MSVC Qt + MSVC compiler).

### Windows PowerShell (adjust the Qt path)
```powershell
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/Qt/6.x.x/mingw_64"
cmake --build build --config Release
```
Run `CPUSchedulingSimulator.exe` from the build output directory. The exact location depends on the CMake generator.

### Linux / macOS
```bash
cmake -S . -B build
cmake --build build -j
./build/CPUSchedulingSimulator
```

## Input rules
- Arrival time >= 0
- Burst time > 0
- Priority >= 0; a smaller number means higher priority
- Time quantum > 0
- Time values are integer units

## Formulas
- Turnaround Time = Completion Time - Arrival Time
- Waiting Time = Turnaround Time - Burst Time
- Response Time = First CPU Start Time - Arrival Time
- Average metric = sum of process metric values / number of processes

This is an educational simulator, not a real kernel scheduler.
=======
# CPU-Scheduling-Simulator
>>>>>>> 4ed324417b7cd51102358a5a406c7a7def9f3b3a
