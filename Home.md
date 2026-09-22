Welcome to the HydroGuard-Bridge-Design wiki!# HydroGuard Truss

**Climate-Resilient Hybrid Truss Design & Minimalist Force Simulator**

| | |
|---|---|
| **Project** | HydroGuard Redundant Hybrid Truss |
| **Event** | Utkarsh 5.0 – Bridge Bust Competition |
| **Institution** | Tripura Institute of Technology, Narsingarh |
| **Date** | September 2026 |
| **Language** | Java 11+ |
| **Status** | Active |

---

## Overview

HydroGuard is a multidisciplinary student project that combines structural engineering principles with computational simulation. The goal was to design a popsicle-stick bridge (≤ 100 sticks + glue) that draws inspiration from real bridges that survived the August 2026 Bhotekoshi–Trishuli floods in Nepal.

Instead of copying a standard competition template, the team started from a real disaster and asked:

> *What structural attributes allowed some bridges to survive while 41 of 63 failed?*

The result is a **Redundant Hybrid Truss** that merges Warren and Howe principles with intentional multi-layer redundancy and strong end supports.

---

## Team

| Name | Branch | Role |
|------|--------|------|
| Samadrita Chakraborty | B.Tech CSE (2nd Year) | Tech Lead & Research Partner |
| Supritam Chakraborty | B.Tech ECE | Team Lead |
| Shubham Das | B.Tech Electrical Engineering | Hardware / Maker Partner |

**Faculty Coordinator:** Dr. Subhrasmita Majumder

---

## Design Philosophy

The HydroGuard design is built on four core principles:

1. **Triangular Stability**  
   Every panel is a triangle (zero degrees of freedom under planar loading).

2. **Hybrid Force Path**  
   Warren-style alternating diagonals for even distribution + selected Howe verticals under the central load point.

3. **Multi-layer Redundancy**  
   Critical chords and joints use 2–3 stick layers so that failure, if it occurs, is progressive rather than sudden.

4. **Strong Abutments + Lateral Resistance**  
   Wide multi-stick end supports (model-scale equivalent of deep foundations) and lateral bracing mindset.

---

## Software Component

A minimalist Java force simulator was developed to demonstrate qualitative force distribution in the HydroGuard geometry.

### Features
- Tension / Compression classification of each member
- Multi-layer capacity checking
- Clear `[OK]` / `[!] OVERLOAD` status
- Runs on any machine with JDK 11 or higher

### How to Run

```bash
javac -d out src/main/java/com/hydroguard/*.java
java -cp out com.hydroguard.Main          # default load
java -cp out com.hydroguard.Main 800      # custom load (Newtons)
