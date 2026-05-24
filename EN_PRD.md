# PRODUCT SPECIFICATION: WOLVESVILLE

## I. DETAILED GAME RULES

### 1. Factions and Characters
* **Villager Faction (Wins when all Mafia die):**
    * **Villager:** Has no special abilities, uses daytime reasoning to find Mafia.
    * **Seer:** Each night, selects 1 player to check if they are "Villager" or "Mafia".
    * **Bodyguard:** Each night, selects 1 player to protect (becomes immune from Mafia's kill). Cannot protect the same player on consecutive nights. Can protect themselves.
    * **Witch:** Has 2 potions for the entire game: **Healing Potion** (resurrects a killed player) and **Killing Potion** (designates 1 player to die). Each night can only choose to use one or none; each potion can be used maximum once.
* **Mafia Faction (Wins when number of Mafia >= number of Villagers alive):**
    * **Mafia:** Wakes up together at night, unanimously selects 1 person to kill. Can kill their own teammates (to create a false scene).

### 2. Operating Sequence
* **Night Phase:** System starts a Night Phase countdown.
    * All abilities (Mafia, Seer, Bodyguard) execute their skills simultaneously to hide phone-tapping behavior.
    * After the common night phase ends, the system reserves a short time period exclusively for the **Witch** to make Save/Kill decisions after learning about the Mafia's victim.
* **Day Phase:** System announces the death. Living players have free discussion time, then proceed to secret ballot voting to lynch the suspected Mafia. The person with the most votes is eliminated.

---

## II. USER STORIES & ACCEPTANCE CRITERIA (AC)

### FEATURE 1: Lobby Management
> **User Story:** As a player, I want to create or join a game room using a room code to gather friends before starting the game.

* **User Story 1 (Create room):** As the Host, I want to create a new game room to get a room code to send to friends.
    * **AC 1:** System has a "Create Room" button. When clicked, the system generates a random room code (4-6 uppercase characters).
    * **AC 2:** The room creator automatically becomes "Room Host" and is the only one with permission to click "Start Game".
* **User Story 2 (Join room):** As a player, I want to enter my name and room code to join the game.
    * **AC 1:** Interface allows entering "Display Name" and "Room Code". Entering the correct room code moves the player to that room's waiting list.
    * **AC 2:** If the name is duplicated in the room, the system requests a different name.
    * **AC 3:** The waiting room screen displays real-time list of names of players who have joined the room.

---

### FEATURE 2: Automatic Role Assignment & Game Start
> **User Story:** As a player, I want the system to automatically assign secret roles to me when the game starts to ensure randomness and fairness.

* **AC 1:** The Host's "Start Game" button is only clickable when the room has 6 or more players.
* **AC 2:** When "Start Game" is clicked, the system automatically shuffles and randomly assigns roles: Mafia, Seer, Bodyguard, Witch, Villager based on the number of players.
* **AC 3:** Each player's screen displays their secret role. If a Mafia, the screen also displays the names of other Mafia on the same team.

---

### FEATURE 3: Synchronized Night Phase Operation (Anti-Cheat Night Phase)
> **User Story:** As a player, I want everyone to have to interact with their phone during the night phase so that no one can be exposed based on phone-tapping behavior.

* **AC 1 (Villager simulation):** When the Night Phase starts (e.g., 60-second countdown), the Villager's screen displays "Sleeping" status but includes a secondary interactive feature (such as selecting who they predict will die or swiping the screen) to pretend they're performing a task.
* **AC 2 (Mafia unanimous kill):** The Mafia's screen displays a list of players. When Mafia members select a victim, other Mafia members see real-time vote counts on their screens. The person with the most Mafia votes when time runs out becomes the kill target.
* **AC 3 (Seer divination):** Seer selects 1 player -> Screen immediately shows result: *"This person belongs to the [VILLAGER] faction"* or *"This person belongs to the [MAFIA] faction"*. Afterwards, the Seer's screen remains in waiting state until night ends.
* **AC 4 (Bodyguard protection):** Bodyguard selects 1 player to protect. System blocks Bodyguard from selecting the same person as the previous night.
* **AC 5 (Witch's independent turn):** After the common night phase ends, the system runs a separate time period (e.g., 20 seconds) dedicated to the Witch.
    * Witch's screen displays: *"Tonight [Victim Name] was killed by Mafia"*.
    * If the Healing Potion hasn't been used, Witch has a [Heal] button.
    * If the Killing Potion hasn't been used, Witch has a list to select [Kill] 1 player or select [Pass].
    * Other roles' screens remain in "Sleeping" state to hide the Witch's turn.

---

### FEATURE 4: Death Logic & Day Phase Discussion
> **User Story:** As a player, I want the system to automatically calculate accurately who dies after a night and manage the day phase discussion time.

* **AC 1 (Calculate survival):** System cross-references night selections:
    * If the Mafia's kill target is protected by Bodyguard **OR** saved by Witch's Healing Potion -> Nobody dies that night.
    * If the Mafia's kill target is not saved/protected -> That person dies.
    * If Witch uses Killing Potion on someone -> That person dies (Bodyguard cannot prevent Killing Potion).
* **AC 2 (Announce results):** When day breaks, the system displays a list of deceased players. If no one dies, display message: *"Last night was peaceful, no one died"*.
* **AC 3 (Death mechanic - Spectator):** Deceased players lose all day phase button permissions and cannot vote. However, their screen displays all roles of all players in the room (card reveal) to watch the rest of the match.
* **AC 4 (Discussion timer):** System activates a day phase discussion countdown (e.g., 3 minutes) for all living players.

---

### FEATURE 5: Voting Phase (Lynch Vote)
> **User Story:** As a living player, I want to vote to eliminate someone I suspect is Mafia.

* **AC 1 (Secret ballot):** During the Vote Phase (45-second countdown), the screen displays a list of living players. The player selects 1 person (or selects Blank Vote). This vote is secret and doesn't display the voter's name on other players' screens during the voting period.
* **AC 2 (Public results):** Immediately after voting time ends, the system clearly displays to everyone: *"Who voted for whom"*.
* **AC 3 (Execution handling):**
    * The person with the most votes gets lynched and changes to "Deceased" status.
    * If the highest vote count is tied (Vote tie) -> System announces that no one is lynched today.

---

### FEATURE 6: Game End Determination (Win/Lose Condition)
> **User Story:** As a player, I want the system to automatically recognize when the game ends to announce the winning faction without debate.

* **AC 1:** Immediately after the Night Phase and Day Vote Phase, the system automatically checks the count of living players.
* **AC 2 (Villagers win):** If the number of living Mafia equals 0 -> Game stops, all players' screens display: **"VILLAGER FACTION WINS!"**.
* **AC 3 (Mafia wins):** If the number of living Mafia >= number of living Villager Faction members -> Game stops, screen displays: **"MAFIA FACTION WINS!"**.
* **AC 4:** When the game ends, all players' screens display a summary table showing the true roles of each player in that match.

---

### III. UNIQUE USER EXPERIENCE REQUIREMENTS (UX REQUIREMENTS)

1. **Screen Lock Prevention:** The system must keep the player's phone screen on throughout the entire game, preventing sleep mode that would interrupt the game or expose notification sounds.
2. **Absolutely No Vibration/Sound Feedback During Night Actions:** All buttons during the Night Phase must not respond with system vibration (Haptic feedback) or "click" sounds to prevent nearby players from detecting the action.
3. **State Sync on Reload:** If a player accidentally reloads the page (F5), the system must re-identify the correct player and maintain the current game state without forcing them to rejoin the room from scratch.
