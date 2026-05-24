# Wolvesville Design Diagrams

## 1. GAME STATE MACHINE

```
┌─────────────────────────────────────────────────────────────────────┐
│                        GAME PHASE FLOW                              │
└─────────────────────────────────────────────────────────────────────┘

                              LOBBY
                            (unlimited)
                                │
                    [Host: Start Game, 6+ players]
                                │
                                ▼
                          ROLE_REVEAL
                          (3 seconds)
                          Players see role
                                │
                        [Auto-advance]
                                │
                                ▼
                            ┌─NIGHT─┐
                            │(60s)  │◄─────────────────────────┐
                            │       │                          │
                    ┌───────┴───────┴─────────┐                │
                    │                         │                │
            [All players act]        [Most voted = kill]   [No Mafia left?]
                    │                         │                │
                    ▼                         ▼                │
            [Mafia: vote]          ┌──WITCH_TURN──┐           │
            [Seer: check]          │   (20s)      │           │
            [Bodyguard: protect]   │              │           │
            [Villager: fake swipe] │[Heal/Kill/?] │           │
            [Witch: wait]          └───────┬──────┘           │
                                          │                    │
                                   [Auto-advance]             │
                                          │                    │
                                          ▼                    │
                                  [Calculate deaths]          │
                                          │                    │
                                          ▼                    │
                                    ┌──DAY──┐                 │
                                    │ (180s)│                 │
                                    │       │                 │
                              [Discuss]    │                 │
                                          │                 │
                                   [Auto-advance]             │
                                          │                    │
                                          ▼                    │
                                  ┌─VOTING─┐                  │
                                  │  (45s) │                  │
                                  │        │                  │
                           [Secret ballot]│                  │
                                          │                  │
                                   [Auto-advance]             │
                                          │                    │
                                          ▼                    │
                                  [CHECK VICTORY]             │
                                  ├─Mafia ≥ Villagers         │
                                  │   → MAFIA WINS ──→ ┌END┐  │
                                  │                    └───┘  │
                                  ├─No Mafia alive            │
                                  │   → VILLAGER WINS ──→ ┌END┐
                                  │                       └───┘
                                  └─Otherwise                 │
                                     → Loop to NIGHT ─────────┘
```

---

## 2. BACKEND ARCHITECTURE LAYERS

```
┌─────────────────────────────────────────────────────────────────────┐
│                     BACKEND ARCHITECTURE                            │
└─────────────────────────────────────────────────────────────────────┘

        ┌───────────────────────────────────────────────────────┐
        │                   FASTIFY SERVER                      │
        │              (HTTP + Socket.io)                       │
        └────────────────────┬────────────────────────────────┘
                             │
        ┌────────────────────┴────────────────────┐
        │                                         │
        ▼                                         ▼
   ┌─────────────┐                      ┌──────────────────┐
   │ Socket.io   │                      │  HTTP Handlers   │
   │ Handlers    │                      │  (REST routes)   │
   └──────┬──────┘                      └──────────────────┘
          │
          │ handlePlayerIntent()
          │
          ▼
   ┌──────────────────────┐
   │ Game Orchestrator    │
   │ ─────────────────    │
   │ • Validate intent    │
   │ • Apply intent       │
   │ • Broadcast delta    │
   │ • Check transitions  │
   └──────┬───────────────┘
          │
          │ query/update
          │
          ▼
   ┌──────────────────────────────────────┐
   │ Game State Machine                   │
   │ ─────────────────────────────────    │
   │ • Current phase                      │
   │ • Player list (alive/dead)           │
   │ • Night actions (votes, checks)      │
   │ • Player roles (secret)              │
   │ • Victory condition check            │
   └──────┬───────────────────────────────┘
          │
          │ get/set
          │
          ▼
   ┌──────────────────────────────────────┐
   │         REDIS (In-Memory DB)         │
   │ ─────────────────────────────────    │
   │ session:{id}                         │
   │ room:{id}                            │
   │ game:{id}                            │
   │ countdown:{id}                       │
   └──────────────────────────────────────┘
```

---

## 3. REAL-TIME DATA FLOW

```
┌─────────────────────────────────────────────────────────────────────┐
│                    REAL-TIME GAME STATE FLOW                        │
└─────────────────────────────────────────────────────────────────────┘

PLAYER ACTION → SOCKET EVENT → ORCHESTRATOR → REDIS → BROADCAST TO ALL

Example: Mafia votes during night

  Player clicks button
         │
         ▼
  socket.emit("night:mafiaVote", { targetId: "xyz" })
         │
         ▼
  Backend handler receives event
         │
         ▼
  Orchestrator.handlePlayerIntent()
  ├─ Validate: Is game in NIGHT phase? ✓
  ├─ Validate: Is player Mafia? ✓
  ├─ Validate: Can't target self? ✓
  │
  └─→ Apply: game.nightActions.mafiaVotes[playerId] = targetId
         │
         ▼
  Redis.setGame(gameId, game)
         │
         ▼
  Orchestrator.broadcastDelta(roomId, delta)
         │
         ├─→ io.to("room:xyz").emit("game:stateUpdated", {
         │       votingProgress: 2/3,  // Don't reveal WHO voted
         │       affectedPlayers: ["mafia_player_1"]
         │   })
         │
         └─→ Only that player sees their own action confirmed
             Other Mafia see vote count update (not who it was)
             Villagers see nothing (don't know voting is happening)
             Witch sees nothing (waiting for their turn)
```

---

## 4. ANTI-CHEAT MECHANISMS

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ANTI-CHEAT FLOW                                  │
└─────────────────────────────────────────────────────────────────────┘

NIGHT PHASE - Prevent Phone-Tapping Detection (MANDATORY TYPING):

  ALL PLAYERS MUST TYPE something (Mafia: real strategy, Others: speculation)
  Nobody sits idle → Everyone's phone shows activity → No role detectable

MAFIA SCREEN                    SEER SCREEN                   VILLAGER SCREEN
─────────────                   ───────────                   ───────────────
┌─────────────────────┐      ┌──────────────────┐          ┌──────────────────┐
│ [Vote buttons]      │      │ [Check button]   │          │ [Chat prompt]    │
│ Votes: 2/3 ✓        │      │ Result: MAFIA ✓  │          │ "Who is Mafia?"  │
│                     │      │                  │          │                  │
│ 💬 MAFIA CHAT       │      │ 💬 SEER CHAT     │          │ [Type answer...] │
│ [REQUIRED: 20+ ch]  │      │ [REQUIRED: 20+]  │          │ "I think Bob..." │
│ "vote Dave,         │      │ "checked Alice   │          │ [Send - BLOCKED] │
│ he's dangerous"     │      │ she's villager   │          │ (need 20+ chars) │
│ [20+ chars ✓]       │      │ so Bob is mafia" │          │ [16/20 chars]    │
│ [Send - ENABLED]    │      │ [20+ chars ✓]    │          │                  │
│ [✓ SUBMITTED]       │      │ [Send - ENABLED] │          │                  │
│                     │      │ [✓ SUBMITTED]    │          │                  │
│ ⏳ Waiting for:     │      │                  │          │ ⏳ Waiting for:  │
│ - Seer              │      │ BODYGUARD SCREEN │          │ - Mafia         │
│ - Bodyguard         │      │ ────────────────────        │ - Seer          │
│ - Witch             │      │┌────────────────────┐       │ - Bodyguard     │
│ - Villagers (1/2)   │      ││ [Protect buttons] │       │ - Witch         │
│                     │      ││ Protected: ✓     │       │ - Villagers (1/2)│
└─────────────────────┘      ││                  │       └──────────────────┘
                             ││ 💬 BODYGUARD     │
                             ││ [REQUIRED: 20+]  │       WITCH SCREEN
                             ││ "protect Alice,  │       ──────────────
                             ││ she looks good"  │      ┌────────────────┐
                             ││ [20+ chars ✓]    │      │ [Waiting]      │
                             ││ [Send - ENABLED] │      │                │
                             ││ [✓ SUBMITTED]    │      │ 💬 WITCH CHAT  │
                             ││                  │      │ [REQUIRED: 20+]│
                             ││ ⏳ Waiting...    │      │ "something     │
                             │└────────────────────┘      │ feels off..."  │
                             │                           │ [20+ chars ✓]  │
                             │                           │ [Send - ENABLED]
                             │                           │ [✓ SUBMITTED]  │
                             │                           │                │
                             │                           │ ⏳ Waiting...  │
                             │                           └────────────────┘

BLOCKING PROGRESSION:
┌────────────────────────────────────────────────────────┐
│ NIGHT PHASE STATUS                                     │
│ ✓ Mafia: voted + typed (20+ chars)                     │
│ ✓ Seer: checked + typed (20+ chars)                    │
│ ✓ Bodyguard: protected + typed (20+ chars)            │
│ ✓ Witch: waiting + typed (20+ chars)                  │
│ ✗ Villager 1: typing (16/20 chars)...                 │
│ ✗ Villager 2: not started                             │
│                                                        │
│ → NIGHT PHASE BLOCKED until all complete              │
│ → OR 50s timeout (auto-submit with random sentence)   │
│                                                        │
│ Countdown: 42s remaining                              │
└────────────────────────────────────────────────────────┘

ANTI-CHEAT RESULT:
✓ All players typing = all phones active
✓ No one detectably idle
✓ Mafia can't hide their activity
✓ Villagers forced to participate
✓ Observer sees uniform phone usage = no role detection


SYNCHRONIZED COUNTDOWN - Prevent Desync Cheating:

Server broadcasts END TIME (not duration):
┌─────────────────────────────────────────────────────────────────┐
│ socket.emit("phase:started", {                                  │
│   phase: "VOTING",                                              │
│   endTime: 1726543210500  ← Unix milliseconds (absolute)        │
│ })                                                              │
└─────────────────────────────────────────────────────────────────┘

Client calculates countdown locally:
┌─────────────────────────────────────────────────────────────────┐
│ countdown = Math.max(0, endTime - Date.now())                   │
│ Updates every 100ms (no server roundtrip needed)                │
└─────────────────────────────────────────────────────────────────┘

Server validates action timestamp:
┌─────────────────────────────────────────────────────────────────┐
│ if (actionTimestamp > phaseEndTime) {                           │
│   reject("Phase already ended")  ← Prevents late votes         │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘


ROLE SECRECY - Prevent Role Leakage:

    ┌─────────────────────────────────────────────────────┐
    │ ROLE_REVEAL Phase (only sent ONCE)                  │
    └─────────────────────────────────────────────────────┘
             │
             ▼
    socket.emit("role:assigned", {
      role: "MAFIA",              ← Sent ONLY to that player
      allies: ["Alice", "Bob"]    ← Only Mafia get allies
    })
             │
             ├─→ Stored in client localStorage
             │
             └─→ NEVER sent back in game state updates
                 (game state never includes roles until END)

    During game:
    ┌──────────────────────────────────────────────────────┐
    │ game.state emits:                                    │
    │ {                                                    │
    │   phase: "NIGHT",                                    │
    │   livingPlayers: ["p1", "p2", ...],                │
    │   nightVotes: { p5: "p3", ... }    ← NO ROLES!     │
    │   /* roles field never included */                  │
    │ }                                                    │
    └──────────────────────────────────────────────────────┘

    After game ends:
    ┌──────────────────────────────────────────────────────┐
    │ socket.emit("game:ended", {                          │
    │   winner: "MAFIA",                                   │
    │   roleReveal: [                                      │
    │     { playerId, role, alive },  ← ALL roles shown   │
    │     ...                          at SAME TIME       │
    │   ]                                                  │
    │ })                                                   │
    └──────────────────────────────────────────────────────┘


VOTE SECRECY - Prevent Vote Peeking:

VOTING PHASE (45 seconds):
┌──────────────────────────────────────────────────────────┐
│ Player votes secretly                                    │
│                                                          │
│ Server broadcasts PROGRESS ONLY:                         │
│ {                                                        │
│   phase: "VOTING",                                       │
│   votesReceived: 6,     ← How many voted so far         │
│   totalVoters: 8        ← How many can vote             │
│   /* Individual votes NEVER sent */                      │
│ }                                                        │
└──────────────────────────────────────────────────────────┘
                          │
                    [All 45 seconds elapse]
                          │
VOTING ENDS:
┌──────────────────────────────────────────────────────────┐
│ Server broadcasts RESULTS ALL AT ONCE:                   │
│ {                                                        │
│   votes: {                                               │
│     "player1": 3,  ← All vote counts shown              │
│     "player2": 2,  simultaneously to prevent             │
│     "player3": 1,  vote-changing based on partial        │
│     "blank": 2                                           │
│   },                                                     │
│   lynched: "player1",                                    │
│   deathMessage: "player1 was lynched!"                   │
│ }                                                        │
└──────────────────────────────────────────────────────────┘
```

---

## 5. FRONTEND STATE MANAGEMENT

```
┌─────────────────────────────────────────────────────────────────────┐
│                   FRONTEND STATE FLOW                               │
└─────────────────────────────────────────────────────────────────────┘

        ┌──────────────────────────────────────────┐
        │  ZUSTAND STORE (useGameStore)            │
        │  ─────────────────────────────────────   │
        │  • gameState (current game)              │
        │  • currentPhase (NIGHT, DAY, etc)        │
        │  • myRole (stored after ROLE_REVEAL)    │
        │  • countdown (synced with server)        │
        │  • livingPlayers / deadPlayers           │
        │  • myActions (local optimistic updates)  │
        └──────────────────────────────────────────┘
                           ▲
                           │
                    setGameState()
                           │
        ┌──────────────────┴──────────────────┐
        │                                     │
        ▼                                     ▼
   ┌──────────────┐                   ┌─────────────────┐
   │ Socket.io    │                   │ localStorage    │
   │ Events       │                   │ (persist on F5) │
   │              │                   │                 │
   │ • Connected  │                   │ • sessionId     │
   │ • game:state │                   │ • playerId      │
   │ • phase:adv  │                   │ • myRole        │
   │ • countdown  │                   │ • roomId        │
   └──────────────┘                   └─────────────────┘
        │                                     ▲
        │                                     │
        └─────────────────┬───────────────────┘
                          │
                          ▼
        ┌──────────────────────────────┐
        │  PAGE COMPONENTS             │
        │  ─────────────────────────   │
        │  NightPhase.tsx              │
        │  DayPhase.tsx                │
        │  VotingPhase.tsx             │
        │  GameEnd.tsx                 │
        │  ↓ useGameStore()            │
        │  ↓ re-render on state change │
        └──────────────────────────────┘
```

---

## 6. COMPLETE FLOW: Join → Play → End

```
┌─────────────────────────────────────────────────────────────────────┐
│                 COMPLETE USER JOURNEY                               │
└─────────────────────────────────────────────────────────────────────┘

USER ACTION                    FRONTEND                         BACKEND
────────────                   ────────                         ───────

[1] User enters name          Home.tsx
    + room code                   │
                                 ▼
                          POST /api/room/join
                                 │
                                 ├──────────────────────→ Validate room code
                                 │                         Check duplicate name
                                 │                         Generate sessionId
                                 │←────────────────────── Return { sessionId, ... }
                                 │
                          Store in localStorage
                          socket.auth = sessionId
                          socket.connect()
                                 │
                                 ▼
[2] Join waiting room        Lobby.tsx
    See player list           Players joined
    Host clicks "Start"          │
                                 ▼
                          socket.emit("game:startGame")
                                 │
                                 ├──────────────────────→ Validate 6+ players
                                 │                        Assign roles
                                 │                        Create game
                                 │                        Store in Redis
                                 │←────────────────────── Broadcast "game:started"
                                 │
                                 ▼
[3] See role reveal          RoleReveal.tsx
    [3 seconds]              Show role + allies (if Mafia)
                             Countdown to night
                                 │
                                 ├──────────────────────→ Auto-advance phase
                                 │
                                 ▼
[4] NIGHT PHASE              NightPhase.tsx
    (60 seconds)             ├─ Mafia: vote
                             ├─ Seer: check
                             ├─ Bodyguard: protect
                             ├─ Witch: waiting
                             └─ Villager: fake swipe
                                 │
                          socket.emit("night:mafiaVote", {...})
                                 │
                                 ├──────────────────────→ Validate action
                                 │                        Update nightActions
                                 │                        Broadcast progress
                                 │←────────────────────── "votingProgress: 2/3"
                                 │
                        [Night 60 sec expires]
                                 │
                                 ├──────────────────────→ Calc kill target
                                 │                        Phase → WITCH_TURN
                                 │←────────────────────── "phase:advanced"
                                 │
                                 ▼
[5] WITCH TURN               WitchTurn.tsx
    (20 seconds)             Show victim: "[Name] was killed"
    Heal or Kill             Buttons: [Heal] [Kill] [Pass]
                                 │
                          socket.emit("witch:heal")
                                 │
                                 ├──────────────────────→ Mark victim saved
                                 │                        Phase → DAY
                                 │←────────────────────── "phase:advanced"
                                 │
                                 ▼
[6] DAY PHASE                DayPhase.tsx
    (180 seconds)            Show: "[Name] was killed"
    Discuss                  Or: "Peaceful night"
                             Player list
                                 │
                        [180 sec expires]
                                 │
                                 ├──────────────────────→ Phase → VOTING
                                 │←────────────────────── "phase:advanced"
                                 │
                                 ▼
[7] VOTING PHASE             VotingPhase.tsx
    (45 seconds)             Select who to lynch
    Secret ballot            Or blank vote
                                 │
                          socket.emit("day:vote", {targetId})
                                 │
                                 ├──────────────────────→ Store vote (secret)
                                 │                        Broadcast progress
                                 │←────────────────────── "votesReceived: 5/8"
                                 │
                        [45 sec expires]
                                 │
                                 ├──────────────────────→ Count votes
                                 │                        Calc lynched player
                                 │                        Check win condition
                                 │←────────────────────── "voting:results"
                                 │
                        ┌────────┴──────────────────────────────┐
                        │                                       │
                   [WIN?]                                   [CONTINUE?]
                        │                                       │
                        ▼                                       ▼
                   GameEnd.tsx                            Back to [4] NIGHT
                   Role reveal
                   Winner announced
                   "Play Again" button
                        │
                        └─→ Loop to Lobby → New game
```

---

## 7. SEQUENCE DIAGRAM: Night Actions (Anti-Cheat)

```
┌─────────────────────────────────────────────────────────────────────┐
│              NIGHT PHASE: Anti-Cheat Synchronization               │
└─────────────────────────────────────────────────────────────────────┘

TIME    MAFIA PLAYER        SEER PLAYER         BODYGUARD       VILLAGER
        (Bob)              (Alice)             (Charlie)       (Diana)
────    ────────────────   ────────────────    ────────────    ────────────

0s      ┌─NIGHT START─┐    ┌─NIGHT START─┐    ┌─NIGHT─┐      ┌─NIGHT─┐
        │ See: voting │    │ See: check   │    │ See:  │      │ See:  │
        │ [Player list]    │ [Player list]     │protect│      │ Swipe │
        │ endTime:1726..   │ endTime:1726..    │[List] │      │[Zone] │
        │ Countdown: 60s   │ Countdown: 60s    │60s    │      │ 60s   │
        └────┬──────────┘  └────┬──────────┘   └───┬──┘      └───┬───┘
             │ 30s later         │ 45s later        │ 15s         │
             │                   │                   │ later       │
             ▼                   ▼                   ▼             ▼
        [CLICKS: "Eve"]     [CLICKS: "Bob"] [CLICKS: "Alice"]  [SWIPES]
        emit(night:         emit(night:      emit(night:        emit(night:
        mafiaVote,          seerCheck,       bodyguard,          villager
        target:Eve)         target:Bob)      protect:Alice)      Swipe)
             │                   │                   │             │
             │                   ▼                   │             │
             │            ┌─SEER KNOWS─┐            │             │
             │            │ Bob = MAFIA │            │             │
             │            │ (shown on   │            │             │
             │            │  screen)    │            │             │
             │            └─────────────┘            │             │
             │                   │                   │             │
             └───────────────────┼───────────────────┴─────────────┘
                                 │
                        [ALL ARRIVE SIMULTANEOUSLY]
                        [BACKEND PROCESSES ALL]
                                 │
                                 ▼
            ┌──────────────────────────────────────────┐
            │  BACKEND (60s elapsed or all acted)     │
            │  ─────────────────────────────────────  │
            │  • Calc Mafia kill = Eve (1 vote)       │
            │  • Seer checked Bob = MAFIA (result)    │
            │  • Bodyguard protected Alice (blocked)  │
            │  • Villager swipe = ignore              │
            │  • Witch: waiting                       │
            │                                         │
            │  → Move to WITCH_TURN                   │
            └──────────────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┬────────────┬────────────┐
                    │                        │            │            │
                    ▼                        ▼            ▼            ▼
            [WITCH SEES]              [OTHERS SLEEP]  [OTHERS SLEEP] [OTHERS SLEEP]
            "Eve killed"              (blank screen)  (blank screen) (blank screen)
            [Heal] [Kill] [Pass]      Countdown: 20s  Countdown: 20s Countdown: 20s
                    │                        │            │            │
            [Witch clicks Pass]       [Can't do anything]               │
                    │                        │            │            │
                    └────────────────────────┼────────────┴────────────┘
                                             │
                                    [WITCH TURN ENDS]
                                             │
                        ┌────────────────────┴────────────────────┐
                        │                                         │
                        ▼                                         ▼
                [ALL SEE DAY START]                   [CALC DEATH]
                "Eve was killed"                      Eve not protected
                OR                                    (Bodyguard protected
                "Peaceful night"                       Alice, not Eve)
                                                     → Eve dies

KEY INSIGHTS:
✓ All players interact simultaneously (no idle detection)
✓ Results hidden until phase ends (no vote peeking)
✓ Seer only sees result (not told others know their role)
✓ Deaths calculated server-side, revealed as batch
✓ No real-time vote updates during night (only progress count)
✓ All messages arrive "at the same time" (from observer POV)
```

---

Done! Here are the key visual representations:

1. **State Machine** - Shows all phase transitions
2. **Backend Architecture** - Data flows through layers
3. **Data Flow** - How player actions become broadcasts
4. **Anti-Cheat** - All 5 mechanisms visualized
5. **Frontend State** - Zustand + Socket integration
6. **Complete Journey** - User flow from join to end
7. **Sequence Diagram** - Night phase synchronization

**Does this visual format make the design clearer? Any sections need adjustment or more detail?**