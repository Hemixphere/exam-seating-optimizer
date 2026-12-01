![Exam Seating Preview](./exam_seating_preview.jpg)

# Algorithmic University Exam Seating & Routine Optimization Engine

A **Python** combinatorial optimization engine automating room and seat allocations across university-wide multi-shift examinations, strictly enforcing a **50% anti-cheating seat isolation rule** with **100% placement verification**.

## Problem
Manual university exam seating and routine scheduling across multiple departments, shifts, and rooms is error-prone and time-consuming, often leading to seat collisions or inadequate spacing.

## Algorithm & Engineering
- **Greedy Constraint-Satisfaction Algorithm:** Allocates students across rooms and shifts while maximizing inter-student distance and preventing same-course adjacency.
- **50% Anti-Cheating Seat Isolation:** Strictly enforces alternating/isolated seating constraints per room capacity.
- **100% Placement Verification:** Automated post-allocation audit ensuring zero unplaced students, zero double-bookings, and full room-capacity compliance.

## Tech Stack
- **Language:** Python
- **Core Concepts:** Combinatorial Optimization, Constraint Satisfaction, Automated Verification

