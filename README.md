# Allen-Bradley CompactLogix Control Suite

> A semester of hands-on Studio 5000 work — PID, FIFO/LIFO, master-slave PLC comms, and a virtual traffic-light system — on real CompactLogix hardware.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Course](https://img.shields.io/badge/course-AUT555-blue)
![PLC](https://img.shields.io/badge/PLC-CompactLogix%205380-red)
![IDE](https://img.shields.io/badge/IDE-Studio%205000-orange)

This repo collects the deliverables from **AUT555 — Advanced Automation** at Seneca Polytechnic. It covers ten labs and a final integration project on Allen-Bradley CompactLogix hardware, programmed in Studio 5000 Logix Designer with ladder logic and structured text. Two `.ACD` projects (`LocalPLC.ACD` and `remote_plc_ZH.ACD`) document a working master/slave architecture between a pair of CompactLogix controllers communicating over EtherNet/IP.

---

## What's inside

The course was taught around CompactLogix 5380 controllers using Studio 5000 Logix Designer and RSLinx for download/connect. Across ten labs the coursework covered the building blocks you'd see in any small-to-medium industrial control system, then assembled them into a final integration project.

### Lab progression

| Lab | Focus |
| --- | --- |
| 1–2 | Studio 5000 fundamentals — projects, tags, ladder rungs, RSLinx |
| 3 | Analog I/O scaling, alarms, and operator interface tags |
| 4 | Sequencers, drum / step logic |
| 5 | **PID loop** — analog input, output drive, manual/auto mode |
| 6 | **FIFO / LIFO** buffers — Add-On Instructions wrapping array logic |
| 7 | Ladder Diagram structured at function-block level |
| 8 | Communication and faulting strategies |
| 9 | Multi-PLC routing and tag scoping |
| 10 | Final integration |

### Final project — master/slave virtual traffic light

The two `.ACD` files in `/studio5000/` form a paired controller setup:

- `LocalPLC.ACD` — master controller, runs the traffic-light state machine, owns the timing tables, publishes status to the slave
- `remote_plc_ZH.ACD` — slave controller, consumes status from the master and runs the pedestrian crosswalk + side-street logic

Both PLCs communicate using **produced/consumed tags over EtherNet/IP** — no MSG instructions in the steady state, so the data updates transparently and the rungs stay readable. PID is reused from Lab 5 (with a real analog input emulating a continuous process), and FIFO/LIFO Add-On Instructions from Lab 6 handle vehicle-count buffering between intersections.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Controllers** | Allen-Bradley CompactLogix 5380 (×2 — master + slave) |
| **IDE** | Studio 5000 Logix Designer |
| **Comms tool** | RSLinx Classic for download/upload |
| **Languages** | Ladder Diagram (LD) + Structured Text (ST) |
| **Network** | EtherNet/IP — Produced / Consumed tags |
| **Patterns** | PID, FIFO/LIFO Add-On Instructions, master/slave routing |

---

## Highlights

- **Master/slave traffic light** — vehicle and pedestrian sequencing across two physical PLCs, fully decoupled via produced/consumed tags
- **Tuned PID loop** — manually tuned starting from a Ziegler-Nichols starting point and refined from a live trend, not just textbook values
- **AOI-wrapped FIFO/LIFO** — clean contracts (`In`, `Out`, `Done`, `Empty`, `Full`) so the buffers drop into other projects without copy-paste
- **Tag aliasing** — physical I/O renamed to descriptive tags, so the ladder reads like prose
- **Structured Text inside ladder** — array indexing and pointer arithmetic done where ST belongs, not forced into rungs

---

## What I learned

- **Produced / Consumed tags are dramatically cleaner than MSG.** MSG instructions work for occasional transfers, but for the steady-state status flow between two CompactLogix controllers, P/C tags are the right tool — and they made the master/slave traffic light pattern straightforward to build.
- **PID tuning is mostly observation.** The trend display was more useful than any tuning rule. Start with a sane gain, watch the response shape, adjust by inspection.
- **AOIs deserve up-front design effort.** Wrapping FIFO and LIFO into AOIs forced me to define a clean contract — what's input, what's output, what's stateful — and the result is reusable across projects.
- **Routing scoping matters early.** Choosing program-scope vs. controller-scope for the right tags removes a whole class of subtle bugs that only show up under fault conditions.

---

## Repo contents

```
.
├── README.md
├── studio5000/
│   ├── LocalPLC.ACD          # Master PLC project
│   └── remote_plc_ZH.ACD     # Slave PLC project
├── labs/                     # AUT555 lab PDFs (1–10)
├── aoi/                      # Exported FIFO / LIFO Add-On Instructions
├── docs/
│   ├── network-diagram.md
│   ├── tag-list.md
│   └── pid-tuning-notes.md
└── assets/                   # Screenshots
```

---

📫 **Harpreet Singh** — [harpreetsingh.cloud](https://harpreetsingh.cloud) · [GitHub](https://github.com/harpreetsingh52004)
