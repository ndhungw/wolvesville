# Wolvesville Design Documentation Index

**Last Updated:** 2026-05-21  
**Status:** Design Phase (Ready for Review & Implementation)

## 📋 Quick Navigation

1. **[Design Specification](./WOLVESVILLE_DESIGN_SPEC.md)** — Complete design document
   - Tech stack details
   - Architecture overview
   - Game flow & state machine
   - Anti-cheat mechanisms

2. **[Visual Diagrams](./diagrams/DESIGN_DIAGRAMS.md)** — ASCII & flow diagrams
   - State machine flow
   - Backend architecture layers
   - Data flow patterns
   - Anti-cheat visualization
   - Complete user journey

## 🏗️ Design Overview

### Tech Stack (Confirmed)
- **Monorepo:** Turborepo + TypeScript
- **Backend:** Fastify + Socket.io + Redis + PostgreSQL
- **Frontend:** React + TanStack + Shadcn (Tailwind v4) + React Query + Redaxios
- **Infrastructure:** Docker (local), cloud TBD for v2

### Key Decisions
- **Authentication:** Session-only for MVP (display name + room code)
- **Room Lifecycle:** Room persists after game ends
- **Real-time Sync:** Event-driven (players send intents, server broadcasts deltas)
- **Data Persistence:** Redis only for MVP (PostgreSQL reserved for v2)

### Architecture Approach
**Game State Machine + Event Bus**
- Authoritative game state in Redis
- Players emit intents (validated against state machine)
- Orchestrator validates, updates state, broadcasts deltas
- Clear phase transitions (LOBBY → ROLE_REVEAL → NIGHT → ... → END)

### Anti-Cheat Measures
1. **Mandatory typing during night** — All players MUST type (Mafia: strategy, Others: speculation). Phase blocks until all complete.
2. **Simultaneous action hiding** — All players interact during night, no idle screens
3. **No vibration/sound feedback** — Disabled during night phase
4. **Synchronized countdowns** — Server sends absolute end times
5. **Role secret keeping** — Roles never in state deltas
6. **State sync on reload** — F5 recovery via session tokens
7. **Vote secrecy** — Results only shown after voting ends
8. **Network timing hiding** — All players send messages during night
9. **Death batch revealing** — Deaths shown as batch at day start

---

## 📝 How to Use This Documentation

**For Implementation Planning:**
- Read `WOLVESVILLE_DESIGN_SPEC.md` section 2 onwards
- Reference diagrams in `diagrams/DESIGN_DIAGRAMS.md` for architecture
- Each diagram has annotations explaining the flow

**For Code Review:**
- Check game state machine (diagram 1) for phase logic
- Backend architecture (diagram 2) for layering
- Anti-cheat (diagram 4) for security details

**For Modifications:**
- Update `WOLVESVILLE_DESIGN_SPEC.md` first
- Add or update diagrams in `diagrams/DESIGN_DIAGRAMS.md`
- Update this index if adding new sections

---

## 🔄 Design Decisions Log

| Decision | Options Considered | Chosen | Why |
|----------|-------------------|--------|-----|
| Tech Stack | Node/Python/Go | Fastify + Socket.io | Fast, mature, good WebSocket support |
| Auth Method | Session-only, Light auth, Device ID | Session-only | Fastest MVP, no persistence needed |
| Room Lifecycle | Auto-delete, Persist, Hybrid | Persist | Players can replay results |
| Real-time Sync | Event-driven, Polling, State machine | State machine + Event-driven | Clear logic, prevents race conditions |
| Data Store | Redis only, Dual-write, Lazy persist | Redis only | Simplest MVP, PostgreSQL ready for v2 |
| Frontend State | Zustand, Redux, Context | Zustand | Lightweight, good for real-time updates |

---

## ✅ Next Steps

1. **User Approval** — Review this design and confirm it looks good
2. **Implementation Plan** — Write detailed step-by-step implementation plan
3. **Development** — Begin building with this spec as reference
4. **Iteration** — Update this design doc as we discover edge cases

---

## 📎 Related Documents

- **EN_PRD.md** — Original product specification
- **VI_PRD.md** — Vietnamese product specification
