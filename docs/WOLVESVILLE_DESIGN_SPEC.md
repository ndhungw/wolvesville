# Wolvesville Game Design Specification

**Document Version:** 1.0  
**Date:** 2026-05-21  
**Status:** Final Design (Approved)  
**Scope:** MVP - Core game mechanics with real-time multiplayer

---

## 1. EXECUTIVE SUMMARY

Wolvesville is a **real-time multiplayer Mafia game** requiring synchronized, anti-cheat game mechanics. Players join a room (6-20 players), are assigned secret roles, and play through night/day phases with simultaneous actions.

**Key Technical Challenge:** Prevent "phone-tapping" detection where observers identify players' roles by watching phone interactions during gameplay.

**Chosen Architecture:** Game State Machine + Event-Driven Backend (Fastify + Socket.io) with Redis state storage.

---

## 2. TECHNOLOGY STACK (CONFIRMED)

### Monorepo Structure
- **Framework:** Turborepo
- **Language:** TypeScript (shared across frontend, backend, shared packages)

### Backend
- **Server Framework:** Fastify (HTTP + REST APIs)
- **Real-time Communication:** Socket.io (WebSocket with fallback)
- **State Store:** Redis (in-memory, fast I/O)
- **Persistence:** PostgreSQL (reserved for v2 features)

### Frontend
- **Framework:** React 18+
- **State Management:** Zustand (lightweight, real-time optimized)
- **API Client:** Redaxios (typed axios instances)
- **Data Fetching:** React Query (TanStack Query)
- **Routing:** TanStack Router
- **UI Components:** Shadcn/ui
- **Styling:** Tailwind CSS v4

### Infrastructure
- **Local Development:** Docker Compose (Redis, PostgreSQL)
- **Database Drivers:** 
  - Redis: `redis` or `ioredis`
  - PostgreSQL: `pg` or Prisma (for v2)

---

## 3. ARCHITECTURE OVERVIEW

### Backend Layering

```
Fastify Server
    ↓
Socket.io Handlers (thin) ← HTTP REST Handlers
    ↓
Game Orchestrator (validates intents, updates state)
    ↓
Game State Machine (maintains game phases & logic)
    ↓
Redis Repositories (get/set game, room, session data)
    ↓
Redis (single source of truth during gameplay)
```

**Key Principle:** Handlers are thin; orchestrator owns game logic.

### Frontend Architecture

```
Zustand Store (useGameStore)
    ↓
Socket.io Events → updateGameState()
localStorage → persist session on F5
    ↓
Page Components (NightPhase, DayPhase, etc)
    ↓
UI Components (Shadcn + custom)
```

---

## 4. PROJECT STRUCTURE

```
wolvesville/
├── packages/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── server.ts                 # Fastify + Socket.io setup
│   │   │   ├── game/
│   │   │   │   ├── state-machine.ts      # Phase logic
│   │   │   │   ├── orchestrator.ts       # Intent validation & state updates
│   │   │   │   ├── validators.ts         # Game rule validation
│   │   │   │   └── types.ts              # TypeScript game types
│   │   │   ├── socket/
│   │   │   │   ├── handlers/
│   │   │   │   │   ├── lobby.ts          # Room creation, join
│   │   │   │   │   ├── game-start.ts     # Role assignment
│   │   │   │   │   ├── night-phase.ts    # Night intents (Mafia, Seer, etc)
│   │   │   │   │   ├── day-phase.ts      # Day discussion
│   │   │   │   │   ├── voting.ts         # Voting phase
│   │   │   │   │   └── game-end.ts       # Results & replay
│   │   │   │   └── events.ts             # Socket event name constants
│   │   │   ├── redis/
│   │   │   │   ├── client.ts             # Redis connection
│   │   │   │   ├── schema.ts             # Redis key naming
│   │   │   │   └── repositories/
│   │   │   │       ├── room.repo.ts
│   │   │   │       ├── game.repo.ts
│   │   │   │       └── session.repo.ts
│   │   │   ├── types/
│   │   │   │   ├── game.types.ts
│   │   │   │   └── socket.types.ts
│   │   │   └── utils/
│   │   │       ├── room-code.ts          # Generate 4-6 char codes
│   │   │       └── role-assignment.ts    # Shuffle roles
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── App.tsx
│   │   │   ├── socket/
│   │   │   │   ├── useSocket.ts          # Socket.io hook
│   │   │   │   └── socket-context.tsx
│   │   │   ├── game/
│   │   │   │   ├── hooks/
│   │   │   │   │   ├── useGameState.ts
│   │   │   │   │   ├── useCountdown.ts
│   │   │   │   │   └── useNoHaptic.ts    # Disable vibration/sound
│   │   │   │   ├── providers/
│   │   │   │   │   └── GameStateProvider.tsx
│   │   │   │   └── types/
│   │   │   │       └── game.types.ts
│   │   │   ├── pages/
│   │   │   │   ├── Home.tsx              # Join/Create
│   │   │   │   ├── Lobby.tsx
│   │   │   │   ├── GameScreen.tsx        # Router
│   │   │   │   ├── RoleReveal.tsx
│   │   │   │   ├── NightPhase.tsx
│   │   │   │   ├── WitchTurn.tsx
│   │   │   │   ├── DayPhase.tsx
│   │   │   │   ├── VotingPhase.tsx
│   │   │   │   └── GameEnd.tsx
│   │   │   ├── components/
│   │   │   │   ├── Countdown.tsx
│   │   │   │   ├── PlayerList.tsx
│   │   │   │   ├── VoteResults.tsx
│   │   │   │   └── RoleReveal.tsx
│   │   │   ├── api/
│   │   │   │   └── client.ts             # Redaxios setup
│   │   │   └── styles/
│   │   │       └── globals.css
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   └── shared/
│       ├── src/
│       │   ├── types.ts                  # Game enums (Role, Phase)
│       │   ├── constants.ts              # Timings, player limits
│       │   └── validators.ts             # Shared validation
│       └── package.json
│
├── docs/
│   ├── DESIGN_INDEX.md                   # This index
│   ├── WOLVESVILLE_DESIGN_SPEC.md        # This file
│   └── diagrams/
│       └── DESIGN_DIAGRAMS.md            # Visual diagrams
│
├── docker-compose.yml
├── turbo.json
├── tsconfig.json
└── package.json
```

---

## 5. DATA MODEL

### Redis Schema

```
session:{sessionId}
  → { playerId, displayName, roomId, createdAt, expiresAt }
  → TTL: 24 hours

room:{roomId}
  → { roomId, hostId, code, createdAt, players: [...], gameId, pastGameIds: [...] }
  → TTL: indefinite (room persists after game)

game:{gameId}
  → {
      roomId, gameId, phase, phaseStartedAt, phaseEndTime,
      roles: { playerId → Role },
      livingPlayers: [playerId], deadPlayers: [{playerId, diedAt, cause}],
      nightActions: { 
        mafiaVotes: {...}, 
        seerCheck: {...}, 
        bodyguardProtect: {...},
        witchHeal/Kill: {...},
        playerTyping: { playerId → { typed: bool, timestamp } }  // Tracks who typed
      },
      nightChats: {
        mafia: [{ playerId, message, timestamp }],  // Only Mafia chat persisted (optional)
        other: {} // Other roles' typing is NOT persisted (for privacy)
      },
      dayVotes: { voterId → targetId },
      winner: "VILLAGER" | "MAFIA" | null,
      endedAt: number | null
    }
  → TTL: 1 hour (allows result viewing, then expires)

countdown:{gameId}:phase
  → { phase, endTime }
  → TTL: 1 hour
```

**Security Note:** Role information is stored server-side only. Never sent in game state deltas until game END.

---

## 6. GAME FLOW & STATE MACHINE

### Phase Sequence (with timings)

| Phase | Duration | What Happens | Auto-advance? |
|-------|----------|--------------|---------------|
| LOBBY | Unlimited | Players join, host waits for 6+ | No (host starts) |
| ROLE_REVEAL | 3 sec | Each player sees their role, Mafia see allies | Yes |
| NIGHT | 60 sec | Mafia chat + vote, Seer checks, Bodyguard protects, all players MUST type, Witch waits | Yes (when all typed + actions done, or 60s timeout) |
| WITCH_TURN | 20 sec | Witch sees victim, chooses heal/kill/pass | Yes |
| DAY | 180 sec | Players discuss (deaths announced at start) | Yes |
| VOTING | 45 sec | Secret ballot vote | Yes |
| [WIN_CHECK] | - | Check victory conditions | Auto |
| END | - | Show results, offer "Play Again" | N/A |

### State Transitions

```
LOBBY --[Host click Start, 6+ players]--> ROLE_REVEAL
ROLE_REVEAL --[3 sec]--> NIGHT
NIGHT --[60 sec or all acted]--> WITCH_TURN
WITCH_TURN --[20 sec or Witch decided]--> DAY
DAY --[180 sec]--> VOTING
VOTING --[45 sec]--> [WIN_CHECK]
  ├─ Mafia ≥ Villagers → END (MAFIA WINS)
  ├─ No Mafia left → END (VILLAGER WINS)
  └─ Otherwise → NIGHT (loop)
```

---

## 7. CORE GAME MECHANICS

### Night Phase Actions (with Mandatory Typing)

**Mafia:**
- See all living players
- Vote unanimously (real-time vote count visible to Mafia only)
- Kill target = most-voted player
- Can kill own teammate
- **MUST CHAT:** Discuss strategy in private Mafia chat (min 20 chars)
- Chat blocks phase advance until all Mafia typed

**Seer:**
- Check one living player
- Instant result shown: "VILLAGER" or "MAFIA"
- Remains idle until night ends
- **MUST TYPE:** Answer prompt "Who seems suspicious and why?" (min 20 chars)
- Typing blocks phase advance until all completed

**Bodyguard:**
- Protect one living player (including self)
- Cannot protect same player 2 nights in a row
- Protection blocks Mafia kill (but not Witch kill)
- **MUST TYPE:** Answer prompt "Who needs protection?" (min 20 chars)
- Typing blocks phase advance until all completed

**Witch:**
- Waits during main night phase
- After night, told who was killed
- Can heal (revive killed player) — one use only
- Can kill someone else — one use only
- Can pass (do nothing)
- Both potions used up → no more actions
- **MUST TYPE:** Answer prompt "What's your gut feeling?" (min 20 chars)
- Typing blocks phase advance until all completed

**Villager:**
- See "sleeping" screen (no actions)
- **MUST TYPE:** Answer prompt "Who do you think is Mafia?" (min 20 chars)
- Typing blocks phase advance until all completed
- Anti-cheat: Forces all players to show phone activity simultaneously

### Day Phase
- All players see who died (or "peaceful night")
- Free discussion (no in-game chat required for MVP)
- Timer visible

### Voting Phase
- Each player votes for one living player to lynch
- Or blank vote (no lynch)
- Votes are secret during voting, public after
- Most voted = lynched
- Tie = no one lynched

### Win Conditions
- **Villagers win:** All Mafia dead
- **Mafia wins:** Mafia ≥ Villagers (tied or majority)
- **Check happens** after night AND after voting

---

## 8. ANTI-CHEAT DESIGN

### 1. Simultaneous Action Hiding + Mandatory Typing (Phone-Tapping Prevention)

**Problem:** Observers can identify roles by watching who's interacting with their phone (typing, clicking, timing).

**Solution:**
- **All players MUST type during NIGHT** — mandatory chat input per role
- **No idle screens** — every role actively engaged in typing
- **Blocking progression** — phase doesn't advance until all players complete typing
- **Role-specific prompts:**
  - **Mafia:** Real strategy chat ("Who should die and why?")
  - **Seer:** Discuss deduction ("Who seems suspicious?")
  - **Bodyguard:** Discuss protection ("Who needs protection?")
  - **Witch:** General speculation ("What's your gut feeling?")
  - **Villager:** Speculate/theorize ("Who do you think is Mafia?")
- **Minimum length:** 20+ characters required before [Send] enabled
- **Timeout safeguard:** If player hasn't sent after 50s, auto-submit random sentence

**Implementation:**
- NightPhase.tsx renders chat input per role (not skippable)
- [Send] button disabled until min length reached
- Backend blocks phase advance until all players typed
- Auto-generate random suggestions if player is stuck
- FallbackLogic: Timeout auto-submit prevents one player holding up game

### 2. No Vibration/Sound Feedback During Night

**Problem:** Even silent clicks leak information via haptic feedback or system sounds.

**Solution:**
- Disable `navigator.vibrate()` API during NIGHT
- Mute all audio contexts
- Remove CSS `:active` visual feedback
- Defer haptic/sound to DAY phase (safe to reveal then)

**Implementation:**
- `useNoHaptic()` hook wraps all button handlers during night
- Disables spring animations, button press effects
- Audio context muted via Zustand flag

### 3. Synchronized Countdowns (No Desync Cheating)

**Problem:** Clock desync could let late votes happen or state-changes be unnoticed.

**Solution:**
- Server sends absolute end times (Unix ms), not durations
- Client calculates: `countdown = endTime - Date.now()`
- Updates locally every 100ms (no server roundtrips)
- Server rejects actions with timestamp > phaseEndTime

**Implementation:**
- Backend: `emit("phase:started", { phase: "NIGHT", endTime: 1726543210500 })`
- Frontend: Countdown hook updates by comparing local time to server endTime
- Backend validation: `if (action.timestamp > game.phaseEndTime) reject()`

### 4. Role Secret Keeping (No Role Leakage)

**Problem:** Observers might decode roles from network traffic or UI rendering patterns.

**Solution:**
- Roles sent only once at ROLE_REVEAL to individual player
- Never included in subsequent game state broadcasts
- Roles only revealed at game END (all at once)
- Dead players immediately granted access (they're spectating anyway)

**Implementation:**
- Backend: Role stored in Redis but removed from game state deltas
- Frontend: Zustand stores role after received
- Validation: Client-side check that player's stored role matches their actions

### 5. State Sync on Page Reload (F5 Recovery)

**Problem:** Players might reload; must rejoin without losing progress or exposing role early.

**Solution:**
- Session ID persists in localStorage
- Backend validates session on reconnect
- Only send current phase state (not full history)
- Role fetched from localStorage if already revealed

**Implementation:**
- Frontend useEffect on mount: read sessionId from localStorage, reconnect
- Backend middleware validates session exists before attaching player
- Don't re-send role if reconnecting (player already has it stored)

### 6. Vote Secrecy (No Vote Peeking)

**Problem:** If votes trickle in, observers could see voting patterns mid-phase.

**Solution:**
- Votes broadcast only after voting ends
- During phase, only show progress ("5 votes received, 8 pending")
- Votes stored server-side only
- Results revealed simultaneously

**Implementation:**
- Backend: accumulates votes in game.dayVotes, doesn't emit individual votes
- Frontend: displays aggregate count during voting
- Result broadcast: all votes + lynch result at once

### 7. Network Request Timing Hiding (No Timing Analysis)

**Problem:** If players send at different times, observers could infer roles by request timing.

**Solution:**
- All Socket.io messages batched (same send/ack pattern)
- All players send "something" during night (even Villagers)
- Backend responds equally to all intents
- Message sizes similar (don't leak role via payload size)

**Implementation:**
- Frontend: All night intents wrapped in generic message format
- Batch emits so timing not correlated to action type
- Backend: Same response type for all intent types

### 8. Death Information Timing (No Instant Death Knowledge)

**Problem:** Deaths revealed in sequence would leak Mafia kill target instantly.

**Solution:**
- Deaths calculated entirely server-side after night phase
- Revealed as batch at DAY phase start
- "Peaceful night" message used if no death (doesn't leak Witch saved)

**Implementation:**
- Backend: Calculate deaths at phase transition, store in game state
- Frontend: Only receives death info when DAY phase starts
- Generic message: "Last night, X was killed" or "Peaceful night"

---

## 9. AUTHENTICATION & SESSION MANAGEMENT

### Session Flow

1. **Join:** Player enters display name + room code
2. **Validate:** Backend checks room exists, name not duplicate
3. **Create:** Generate sessionId (UUID), store in Redis
4. **Return:** Send sessionId to client
5. **Store:** Client saves to localStorage
6. **Connect:** Socket.io connects with sessionId as auth token
7. **Validate:** Backend checks sessionId, attaches player to socket
8. **Reconnect (F5):** Client reads localStorage, reconnects with same sessionId

**TTL:** 24 hours (plenty for one game)

---

## 10. TESTING STRATEGY (MVP)

### Manual Testing Priorities
1. **State Transitions:** Game progresses through all phases correctly
2. **Role Secrecy:** Roles never leak via network/UI
3. **Vote Accuracy:** Votes counted correctly, tie-breaking works
4. **Anti-Cheat:** All players interact during night (visual inspection)
5. **Sync on Reload:** F5 rejoins without state loss

### Multi-Client Testing
- Open same room in 2+ browser tabs/windows
- Verify state updates reach all simultaneously
- Check role-specific screens show correctly

---

## 11. ERROR HANDLING

### Client-Side
- Invalid phase transition attempts → show error toast
- Network disconnect → auto-reconnect with exponential backoff
- Session expired → redirect to join screen

### Server-Side
- Invalid intent (wrong phase, wrong role) → reject with reason
- Redis connection failure → queue intents, retry on reconnect
- Duplicate intent received → idempotent (apply once)

---

## 12. FUTURE FEATURES (v2+)

NOT in MVP, but architecture supports:

- PostgreSQL persistence: Game history, player stats
- Authentication: Email/password login
- ELO ratings: Track player skill
- Analytics: Game statistics, win rates
- Chat: In-game discussion (Discord-style)
- Custom roles: User-defined role tweaks
- Spectator mode: Join to watch
- Tournament brackets: Multi-game matches

---

## 13. DESIGN REVIEW CHECKLIST

✅ Game phases and transitions clear?  
✅ Anti-cheat measures sufficient for casual home play?  
✅ Real-time sync strategy viable with Socket.io?  
✅ Redis schema supports all required queries?  
✅ Frontend state management (Zustand) handles real-time updates?  
✅ Session persistence (F5) strategy solid?  
✅ Error handling covers critical paths?  
✅ Scale considerations (6-20 players per game) addressed?  

---

## 14. NEXT STEPS

1. **Design Review:** User reviews and approves this spec
2. **Implementation Plan:** Detailed task breakdown
3. **Development:** Begin coding
4. **Testing:** Manual + unit tests for game logic
5. **Launch MVP:** Playable game with core mechanics

---

**End of Design Specification v1.0**
