# Homelab Planner

## What was asked
A blue-team homelab planner for SOC practice: VM list with RAM/CPU/disk and a running total against the PC's resources, a network diagram that updates from the VM list, build phases as a checklist, a downloads list, a £ cost tracker and a lab notes log. On-device only, with no passwords or real network IPs.

## What was built
One self-contained `index.html` (no libraries), seven tabs:
- **Overview**: enter your PC's threads, RAM and disk plus what to keep back for Windows. Live meters show the lab against that budget, with warnings when over.
- **VMs**: add, tick on/off and delete VMs (name, role, vCPU, RAM, disk, network segment). Pre-filled with SIEM, Windows target, Linux target and Kali.
- **Network**: SVG diagram of host, three isolated segments (Management, Lab LAN, Attack net) and VMs, redrawn from the list.
- **Phases**: hypervisor, Windows target, Linux, Sysmon, SIEM, log forwarding, attack simulation, each with tickable steps.
- **Downloads**: preset tool/ISO list plus your own, with ticks.
- **Costs**: £ shopping list with bought ticks and totals.
- **Notes**: dated lab log.

All saved in localStorage (try/catch). Names are placeholders only; no IP fields exist by design.

## How to use
Set your PC specs on Overview, adjust the VMs until the meters go green, then work down Phases. Log what you break in Notes.

## Ideas for v2
- Export/import the plan as JSON
- Per-VM notes and snapshot names
- Optional placeholder IP plan (documentation ranges only)
- Presets (low-spec 16 GB PC, SOC-in-a-box)
- Link phases to the study guides in the hub
