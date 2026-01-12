# Autonomous Agents Instruction Manual

This project utilizes a multi-agent architecture to build `global-conquest-web`. Below are the agent definitions and project standards.

## 🤖 The Agents

| Agent Name | Role | Responsibilities |
| :--- | :--- | :--- |
| **`game-logic-core`** | **Rule Enforcer** | Handles the State Machine (Phases: Draft -> Attack -> Fortify). Writes unit tests for game logic. Ensures no illegal moves are possible. |
| **`map-ui-renderer`** | **Visuals** | Interactive Map components (SVG paths for countries). HUD overlays (Cards, Dice results). Animations for attacks. |
| **`socket-ops`** | **Networking** | WebSocket server setup. Payload validation (DTOs). Handling race conditions and player synchronization. |

## 📐 Project Rules & Architecture

### 1. State Management
* **Single Source of Truth:** The Game State lives on the server (memory/Redis). Clients receive snapshots.
* **Immutability:** All game logic functions must return a *new* state object; never mutate the state directly.

### 2. Code Style
* **Strict TypeScript:** No `any` types. All game entities (Territories, Cards, Players) must have defined Interfaces.
* **Functional Core:** Keep game logic pure and separate from Next.js API routes or Socket handlers.

### 3. The "Risk" Protocol
* All socket events must follow the pattern: `VERB_SUBJECT` (e.g., `ATTACK_TERRITORY`, `END_TURN`).