# Tic-Tac-Toe Game Using 8051 Microcontroller

## Project Overview

This project involves the design and implementation of a microcontroller-based Tic-Tac-Toe game using the AT89C51 (8051 family) microcontroller.

The system provides an interactive gaming experience through a 4×4 matrix keypad, a 32×2 LCD, and a 3×3 LED display board. The game supports two operating modes: Player-versus-Player (PvP) and Player-versus-AI (PvAI).

The project demonstrates practical applications of embedded systems, microcontroller programming, digital hardware interfacing, and assembly language development.

## Key Features

- **Two Game Modes:** Supports Player-versus-Player and Player-versus-AI gameplay.
- **Keypad-Based Input:** Uses a 4×4 matrix keypad to receive player selections.
- **LED Game Board:** Displays the 3×3 Tic-Tac-Toe board using LEDs.
- **LCD Interface:** Uses a 32×2 LCD to display game instructions, player information, and game status.
- **AI Opponent:** Implements rule-based decision-making to identify winning opportunities and block the opponent's winning moves.
- **Win and Draw Detection:** Checks game conditions to determine the winner or a draw.
- **Hardware Interfacing:** Uses cascaded shift registers to expand the available output connections.

## Hardware Components

| Component | Purpose |
|---|---|
| AT89C51 Microcontroller | Main processing and control unit |
| 4×4 Matrix Keypad | Player input |
| 32×2 LCD | Game instructions and status display |
| 3×3 LED Board | Visual representation of the game |
| 74HC595 Shift Registers | Serial-to-parallel output expansion |
| Connecting Components | Circuit implementation and interfacing |

## System Architecture

The system consists of three major functional sections:

### 1. Input Section

The 4×4 matrix keypad allows players to select positions on the Tic-Tac-Toe board and interact with the game.

### 2. Processing Section

The AT89C51 microcontroller processes player inputs, updates the game state, checks winning conditions, and executes the AI decision-making logic.

### 3. Output Section

The system provides visual feedback through:

- A 3×3 LED board showing the current game state.
- A 32×2 LCD displaying instructions, player turns, and game results.

Three cascaded 74HC595 shift registers are used to expand the microcontroller's output capabilities.

## Game Modes

### Player-versus-Player (PvP)

Two players compete against each other by taking turns selecting positions on the 3×3 game board.

### Player-versus-AI (PvAI)

A human player competes against a rule-based AI opponent.

The AI decision-making logic considers:

- Identifying available winning moves.
- Blocking the opponent's potential winning moves.
- Selecting an available position when no immediate winning or blocking move exists.

## Software Implementation

The system is programmed using **8051 Assembly Language** for the AT89C51 microcontroller.

Major programming concepts include:

- Microcontroller instruction set programming.
- Keypad scanning and input processing.
- LCD interfacing.
- LED output control.
- Shift register communication.
- Game-state management.
- Conditional branching and decision-making logic.
- Win and draw condition detection.

## Simulation and Testing

Proteus simulation was used for circuit implementation and functional testing.

The simulation helped evaluate the interaction between the microcontroller, keypad, LCD, LED board, and shift registers.

## Technologies and Engineering Concepts

- AT89C51 Microcontroller
- 8051 Assembly Language
- Embedded Systems
- Digital Electronics
- Hardware Interfacing
- Matrix Keypad Interfacing
- LCD Interfacing
- LED Control
- 74HC595 Shift Registers
- Proteus Simulation
- Basic Rule-Based AI

## My Contributions

As a member of the project team, my primary contributions included:

- **Circuit Design:** Contributed to the initial design and development of the hardware circuit, including the interfacing of the microcontroller with input and output components.
- **Algorithm Development:** Designed the initial game algorithm, establishing the basic logic and decision-making approach for the Tic-Tac-Toe system. The algorithm was subsequently modified and refined during collaborative development.
- **System Development:** Participated in the early-stage system design and helped establish the foundation for the hardware and software implementation.

## Team Collaboration

This project was developed collaboratively, with team members contributing to hardware design, assembly language programming, interfacing, simulation, and system testing.


## Academic Information

- **Project:** Microcontroller-Based Tic-Tac-Toe Game
- **Course:** [Course name]
- **Institution:** Islamic University of Technology (IUT)
- **Project Type:** Group Academic Engineering Project
- **Microcontroller:** AT89C51
- **Programming Language:** 8051 Assembly

## Repository Structure

```text
8051-tic-tac-toe-game/
│
├── README.md
├── report.pdf
│
├── source/
│   └── tic_tac_toe.asm
│
├── simulation/
│   └── proteus_project.pdsprj
│
└── images/
    ├── circuit_diagram.png
    └── gameplay.png
```

## Future Improvements

- Improve the AI decision-making strategy.
- Add difficulty levels for the AI opponent.
- Improve the user interface and game status display.
- Expand the game with additional interactive features.

