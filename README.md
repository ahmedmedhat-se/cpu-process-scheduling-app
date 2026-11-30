# CPU Process Scheduling Simulator

A web-based educational application that simulates CPU scheduling algorithms, visualizes execution as Gantt charts, and compares algorithm performance on the same workload.

> Developed by Ahmed Medhat. Researched and documented by Daniel Emad and Kareem Majed.

## Overview
The simulator is intended for operating systems students and instructors. A user defines a set of processes, selects a scheduling algorithm, and runs the simulation step by step or to completion. The application shows which process holds the CPU at each time unit and reports the resulting performance metrics.

Its algorithms and metric formulas follow Operating Systems Lecture 6 (CPU Scheduling). The simulator models scheduling with a virtual clock and does not execute real operating-system processes. It runs entirely in the browser, with no backend and no database.

## Operating Systems Background
A single CPU core can execute only one process at a time, while many processes may be ready to run. The CPU scheduler decides which ready process receives the CPU next. In this simulator a process is **not yet arrived** until its arrival time, **ready** while it waits in the ready queue, **running** while it holds the CPU, and **completed** when its burst is finished. Input and output waiting is not modeled, so each process has a single CPU burst.

```mermaid
stateDiagram-v2
    [*] --> NotArrived
    NotArrived --> Ready : arrival time reached
    Ready --> Running : selected by the scheduler
    Running --> Ready : quantum expired (Round Robin)
    Running --> Completed : remaining burst = 0
    Completed --> [*]
```

A scheduling algorithm is **non-preemptive** if a running process keeps the CPU until it finishes, and **preemptive** if the scheduler may take the CPU away earlier. First Come, First Served (FCFS) runs processes in arrival order; it is simple, but a long process at the front delays every process behind it. Shortest Job First (SJF) runs the available process with the shortest burst, which gives the lowest average waiting time among non-preemptive algorithms but can delay long processes. Priority scheduling runs the available process with the highest priority, where a lower number means higher priority, and can delay low-priority processes. Round Robin is preemptive: each process receives the CPU for at most one time quantum and then returns to the end of the ready queue, which improves response time for short and interactive work.

Algorithms are compared with the following metrics.

| Metric | Formula |
|---|---|
| Turnaround Time (TAT) | Completion Time − Arrival Time |
| Waiting Time (WT) | Turnaround Time − Burst Time |
| Response Time (RT) | First CPU Time − Arrival Time |
| Average Waiting Time | Sum(WT) / N |
| CPU Utilization | Busy time ÷ elapsed time |
| Throughput | Completed processes ÷ elapsed time |

```mermaid
flowchart LR
    A["Arrival"] --> TAT
    B["Burst"] --> WT
    S["First CPU time"] --> RT
    C["Completion"] --> TAT["Turnaround = Completion - Arrival"]
    A --> RT["Response = First CPU - Arrival"]
    TAT --> WT["Waiting = Turnaround - Burst"]
    TAT --> AVG["Averages over N processes"]
    WT --> AVG
    RT --> AVG
    C --> TP["Utilization and throughput<br/>from the timeline"]
```

## Features
| Area | Capability |
|---|---|
| Workload | Inline process editor: add, edit, and delete processes with input validation |
| Configuration | Algorithm selector; time quantum input (Round Robin only); the priority column is hidden when the selected algorithm does not use priority |
| Execution | Run, Pause, Step, and Reset controls; speed control (Slow, Normal, Fast) |
| Visualization | Gantt chart with a time axis and highlighting of the running process |
| Per-process metrics | Table with Arrival, Burst, Start, Completion, Waiting, Turnaround, and Response |
| Aggregate metrics | Dashboard with average WT, average TAT, average RT, CPU utilization, and throughput |
| Comparison | Table that runs all four algorithms on the same workload |

## Architecture
The project has three layers. Dependencies point downward only.

```mermaid
flowchart TB
    UI["UI - src/ui/<br/>React components, useSimulation hook"]
    ENG["Engine - src/engine/<br/>SimulationEngine, policies, timeline, metrics"]
    DOM["Domain - src/domain/<br/>Pure types"]
    UI --> ENG
    ENG --> DOM
    UI --> DOM
```

| Layer | Why it exists | May not depend on |
|---|---|---|
| Domain | Gives every layer one shared definition of processes, simulation state, timeline segments, and metrics, using types only | Engine, UI, any external package |
| Engine | Holds all scheduling logic as pure TypeScript so it can be tested and reused without React | UI, React |
| UI | Presents state and collects input; the `useSimulation` hook owns an engine instance and exposes run, pause, step, and reset | Nothing is decided here; scheduling logic stays in the engine |

The engine accepts a `ProcessInput[]` and a `SimulationConfig`, and exposes `step()`, `runToCompletion()`, `getState()`, and `getMetrics()`. Each algorithm implements a common `SchedulingPolicy` interface, so the engine does not depend on which algorithm is active.

### Engine Components
```mermaid
classDiagram
    class SimulationEngine {
        step()
        runToCompletion()
        getState()
        getMetrics()
    }
    class SchedulingPolicy {
        <<interface>>
    }
    class FCFS
    class SJF
    class Priority
    class RoundRobin
    class TimelineRecorder
    class computeMetrics {
        <<pure function>>
    }
    SimulationEngine --> SchedulingPolicy : delegates selection
    SimulationEngine --> TimelineRecorder : records ticks
    SimulationEngine ..> computeMetrics : metrics from timeline
    SchedulingPolicy <|.. FCFS
    SchedulingPolicy <|.. SJF
    SchedulingPolicy <|.. Priority
    SchedulingPolicy <|.. RoundRobin
```

### Runtime Interaction
```mermaid
sequenceDiagram
    actor User
    participant UI as React components
    participant Hook as useSimulation
    participant Engine as SimulationEngine
    participant Policy as SchedulingPolicy
    participant Rec as TimelineRecorder

    User->>UI: Run or Step
    UI->>Hook: run() or step()
    loop each time unit
        Hook->>Engine: step()
        Engine->>Policy: select next process
        Policy-->>Engine: chosen process
        Engine->>Rec: record tick (running or idle)
    end
    Hook->>Engine: getState(), getMetrics()
    Engine-->>Hook: state, timeline, metrics
    Hook-->>UI: updated view data
    UI-->>User: Gantt chart and metrics update
```

### Data Flow
```mermaid
flowchart LR
    E["Process editor<br/>ProcessInput[]"] --> CFG(("Simulation<br/>setup"))
    S["Algorithm and quantum<br/>SimulationConfig"] --> CFG
    CFG --> ENG["SimulationEngine"]
    ENG --> ST["State"]
    ENG --> TL["Timeline"]
    ENG --> MT["Metrics"]
    ST --> G["Gantt chart<br/>running-process highlight"]
    TL --> G
    MT --> PT["Per-process table"]
    MT --> AD["Aggregate dashboard"]
```

### Configuration Rules
```mermaid
flowchart TD
    SEL["Algorithm selector"] --> Q{"Algorithm?"}
    Q -- FCFS --> F["Priority column hidden<br/>Quantum input hidden"]
    Q -- SJF --> J["Priority column hidden<br/>Quantum input hidden"]
    Q -- Priority --> P["Priority column shown<br/>Quantum input hidden"]
    Q -- Round Robin --> R["Priority column hidden<br/>Quantum input shown"]
```

### Simulation Controls
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : Run
    Idle --> Idle : Step (advance one time unit)
    Running --> Paused : Pause
    Paused --> Running : Run
    Paused --> Paused : Step
    Running --> Finished : all processes completed
    Paused --> Finished : all processes completed
    Idle --> Idle : Reset
    Running --> Idle : Reset
    Paused --> Idle : Reset
    Finished --> Idle : Reset
```

### Algorithm Comparison Flow
```mermaid
flowchart LR
    W["Same workload<br/>ProcessInput[]"] --> F["FCFS engine run"]
    W --> J["SJF engine run"]
    W --> P["Priority engine run"]
    W --> R["Round Robin engine run"]
    F --> T["Comparison table"]
    J --> T
    P --> T
    R --> T
```

## Project Structure
```bash
.
├── src/
│   ├── domain/
│   │   ├── process.ts
│   │   ├── simulation.ts
│   │   ├── timeline.ts
│   │   └── metrics.ts
│   ├── engine/
│   │   ├── SimulationEngine.ts        # step, runToCompletion, getState, getMetrics
│   │   ├── policies/
│   │   │   ├── SchedulingPolicy.ts    # policy interface
│   │   │   ├── fcfs.ts
│   │   │   ├── sjf.ts
│   │   │   ├── roundRobin.ts
│   │   │   └── priority.ts
│   │   ├── timeline/
│   │   │   └── TimelineRecorder.ts    # merges adjacent ticks into Gantt segments
│   │   └── metrics/
│   │       └── computeMetrics.ts      # pure metrics function
│   └── ui/
│       ├── useSimulation.ts           # hook that owns the engine instance
│       └── ...                        # components: editor, controls, Gantt chart, metrics, comparison
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Scheduling Rules
| Rule | Behavior |
|---|---|
| CPU model | Single core; one CPU burst per process |
| Time | Integer time units only; no fractional values |
| Priority | Lower numerical value means higher priority |
| Tie-breaking | Ties on the algorithm's selection key are resolved by earlier arrival, then by input order |
| Preemption | Only Round Robin is preemptive, after the configured time quantum; FCFS, SJF, and Priority are non-preemptive |
| Idle CPU | When no process is ready, the CPU is idle and each idle tick is recorded in the timeline |
| Metrics | Computed from the finished timeline using the formulas in the Operating Systems Background section |

```mermaid
flowchart TD
    A([Start time unit]) --> B[Move arrived processes to the ready queue]
    B --> C{Ready queue empty<br/>and no running process?}
    C -- Yes --> D[Record idle tick]
    C -- No --> E{Next process<br/>must be selected?}
    E -- Yes --> F["Policy selects next process<br/>ties: earlier arrival, then input order"]
    E -- No --> G
    F --> G[Execute one time unit]
    G --> H{Remaining burst = 0?}
    H -- Yes --> I[Mark process completed]
    H -- No --> J{Round Robin and<br/>quantum expired?}
    J -- Yes --> K[Return process to ready queue]
    J -- No --> L
    I --> L[Advance virtual clock]
    K --> L
    D --> L
    L --> M{All processes<br/>completed?}
    M -- No --> A
    M -- Yes --> N([Compute metrics])
```

## Tech Stack
| Technology | Justification |
|---|---|
| React | Component model suits a view that re-renders on every simulation step |
| TypeScript | Static types make the domain model explicit and catch engine errors before runtime |
| Vite | Minimal configuration and a fast development server for a client-only application |
| Bootstrap 5 | Provides layout, tables, and form controls without custom CSS |
| Vitest | Runs TypeScript tests directly and shares the Vite configuration |
| Git and GitHub | Change history and collaboration among team members |

## Getting Started
Node.js and npm must be installed.

```bash
git clone <repository-url>
cd <repository-folder>
npm install
npm run dev
npm run test
```

`npm run dev` starts the development server and prints the local address (the Vite default is `http://localhost:5173`). `npm run test` runs the Vitest suite.

## Available Scripts
| Script | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Serve the production build locally |
| `npm run test` | Run the Vitest suite |

## Implementation Status
| Component | Status |
|---|---|
| Domain types | Complete |
| Engine with FCFS, SJF, Priority, and Round Robin | Complete |
| Timeline recorder and metrics computation | Complete |
| `useSimulation` hook | Complete |
| Inline process editor with validation | Complete |
| Algorithm selector, time quantum input, and priority column auto-hide | Complete |
| Run, Pause, Step, Reset, and speed controls | Complete |
| Gantt chart with time axis and running-process highlight | Complete |
| Per-process metrics table and aggregate dashboard | Complete |
| Algorithm comparison table | Complete |
| Vitest suite for policies and engine | Complete |
| Extensions: preemptive Priority, SRTF, MLFQ, priority aging | Planned |

```mermaid
flowchart LR
    D["Domain types"] --> E["Engine and four policies"]
    E --> T["Timeline and metrics"]
    T --> H["useSimulation hook"]
    H --> U["UI: editor, selector, controls,<br/>Gantt chart, metrics, comparison"]
    E --> V["Vitest suite:<br/>policies and engine"]
    U --> X["Planned extensions:<br/>preemptive Priority, SRTF, MLFQ, aging"]
    style D fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style E fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style T fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style H fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style U fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style V fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style X fill:#555555,stroke:#999999,color:#ffffff
```

Green nodes are complete; the grey node is planned.

## Testing Strategy
Tests are written with Vitest. The scheduling logic is pure TypeScript with no dependency on React, so tests call it directly with fixed inputs and compare the output to expected results. The same input always produces the same output, so expected values can be checked by hand against the lecture formulas.

| Layer | What is tested | Why |
|---|---|---|
| Policies | Next-process selection for each algorithm, including tie-breaking and Round Robin rotation | Ordering errors are the most likely defect in a scheduling algorithm |
| Engine | Step and run behavior, arrival handling, idle periods, completion, single-process and equal-arrival workloads | The engine combines policies, the clock, and the timeline, so interaction errors appear here |
| Metrics | `computeMetrics` is a pure function and can be tested with fixed timelines; no dedicated suite is listed in the current status | Results must match the lecture formulas |
| UI | Not covered by automated tests | The UI only presents data; scheduling decisions are made in the engine |

```mermaid
flowchart BT
    P["Policies<br/>pure selection logic"] --> EN["Engine<br/>clock, queue, timeline"]
    EN --> M["Metrics<br/>pure function"]
    M --> UI["UI<br/>presentation only"]
    style P fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style EN fill:#1f6f43,stroke:#2ea66a,color:#ffffff
    style M fill:#8a5a00,stroke:#d49a1a,color:#ffffff
    style UI fill:#555555,stroke:#999999,color:#ffffff
```

Green layers have tests, amber has no dedicated suite listed, and grey is not covered by automated tests.

## Design Decisions
| Decision | Reasoning |
|---|---|
| Lecture as the specification | Algorithms and metric formulas follow Lecture 6, so results can be verified against course material |
| Integer time units | Keeps the clock exact, avoids rounding in metrics, and makes expected values easy to verify by hand |
| Single core, one burst per process | Isolates the scheduling decision; multi-core and I/O blocking are outside the lecture scope |
| Only Round Robin is preemptive | Matches the four algorithms as presented; preemptive variants are listed as future work |
| Waiting time derived from turnaround | Waiting Time = Turnaround Time − Burst Time, as defined in the lecture, so the two metrics stay consistent |
| Tie-break by arrival, then input order | Gives a deterministic result for equal keys, so identical workloads always produce identical timelines |
| Priority column hidden when unused | Avoids asking for input that the selected algorithm ignores |
| Idle ticks recorded | Makes gaps between arrivals visible in the Gantt chart and keeps elapsed time consistent in utilization and throughput |
| Policy interface | Each algorithm is a separate implementation behind one interface, so adding an algorithm does not change the engine |
| Engine independent of React | Allows the logic to be tested without rendering and keeps the UI replaceable |

## License
This project was developed as university coursework. All rights reserved by the authors. No part may be reproduced or distributed without their written permission.