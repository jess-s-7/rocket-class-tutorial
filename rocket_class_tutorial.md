# Rocket Class Tutorial

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?logo=typescript)
![Node.js](https://img.shields.io/badge/Node.js-22+-green?logo=node.js)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Introduction
The **Rocket class** is a TypeScript-based simulation module that models key aspects of space missions, including crew management, fuel handling, and launch execution.

With this class, you can create and configure `Rocket` objects that simulate operations like adding crew members, refueling, and initiating a launch sequence. It’s designed for developers learning or demonstrating TypeScript fundamentals in an educational setting.

The primary use case for this module is to help developers practice writing and executing class-based logic in TypeScript. By following the provided examples, you’ll learn how to structure classes, manage state, and handle simple simulation logic.

In short, the Rocket class helps you understand TypeScript object-oriented design through an interactive, hands-on example that’s both functional and directly runnable in Node.js.

### What You’ll Learn
- How to define and instantiate a TypeScript class.
- How to manage state with properties and methods.
- How to handle errors and validation logic.
- How to run and modify a TypeScript project in Node.js.

---

## Why Use the Rocket Class
The **Rocket class** lets you simulate key stages of a space mission using clear, modular TypeScript methods. It provides a straightforward way to understand how class-based logic and state management work in practice.

### Features and Benefits
- **Hands-on learning** — Observe how TypeScript classes, methods, and properties interact by running and modifying a working simulation.
- **Practical examples included** — Demonstrates adding crew, refueling, and launching.
- **Focused methods for clarity** — Each operation is represented by a single, purpose-driven method:  

  | Method | Description |
  |---------|-------------|
  | `addCrewMembers()` | Add one or more crew members to your rocket. |
  | `refuel()` | Refill the rocket’s fuel supply. |
  | `launch()` | Execute a launch and return a detailed `LaunchReport`. |

- **Node.js + TypeScript ready** — Works seamlessly with Node 22+ and TypeScript 5.9.
- **Developer-friendly** — Great for both learners and educators exploring class-based design.

By using the Rocket class, you can practice real-world TypeScript concepts in a code-driven environment. 

---

## Before You Begin
Before you start, make sure you have the following tools and files ready.

### Requirements
- **Node.js (v22 or higher)** — Required to execute the TypeScript examples.
- **npm (Node Package Manager)** — Used to install dependencies and run scripts.
- **TypeScript (v5.9.3)** — The Rocket class is written in TypeScript. Compiler settings are defined in `tsconfig.json`.

Each tool has a specific purpose:
- Node.js allows direct execution of TypeScript files.
- npm ensures consistent dependency management.
- TypeScript enforces strict type safety and better code clarity.

### Setup
```bash
git clone https://github.com/apollographql-education/rocket-assignment.git
cd rocket-assignment
npm install
npm start
```

### Primary Files
- `Rocket.ts` — Contains the main `Rocket` and `LaunchReport` classes.  
- `usage-example.ts` — Demonstrates how to instantiate and use the Rocket class.  
- `package.json` — Defines scripts and dependencies.  
- `tsconfig.json` — Configures the TypeScript compiler.  

The project runs `.ts` files directly without emitting `.js` files (`noEmit: true` in `tsconfig.json`).

---

## Developer Reference
### Importing the Rocket Class
The repository uses ES module syntax (`"type": "module"` in `package.json`):
```typescript
import { Rocket } from './Rocket.ts';
```
*(If you compile to JavaScript, use `./Rocket.js` instead.)*

### Launch Output
The `launch()` method returns a structured `LaunchReport` with:
- `rocketName`
- `crewCount`
- `crewList`
- `fuelConsumed`
- `remainingFuel`
- `successful`

You can call `.toString()` on the report to print a formatted summary.

### Error Handling
The class includes validation logic:
- Prevents adding too many crew members.
- Throws errors if launched without enough fuel or crew.
- Disallows refueling or adding crew after launch.

All errors are thrown synchronously and should be caught using `try/catch` blocks in your script.

### Educational Context
The project is part of a **developer education assessment** and meant for **learning and demonstration**, not production deployment.

### File Relationships
`npm start` runs `usage-example.ts`, which imports and executes the `Rocket` class from `Rocket.ts` — demonstrating modular TypeScript design.

---

## How to Use the Rocket Class
Follow these steps to explore the module:

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Example Scenarios
```bash
npm start
```
This executes `usage-example.ts`, showcasing how the class methods work together.

### 3. Explore the Methods
Open `Rocket.ts` in your editor to review its logic:
- `addCrewMembers()` — Adds one or more crew members.
- `refuel()` — Refuels the rocket up to its maximum capacity.
- `launch()` — Initiates the launch and returns a `LaunchReport`.

#### Example Code
```typescript
import { Rocket } from './Rocket.ts';

const rocket = new Rocket('Falcon 9', 1000, 7, 25);
rocket.addCrewMembers('Neil Armstrong', 'Buzz Aldrin');
rocket.refuel(750);
console.log(rocket.launch().toString());
```

#### Example Output
```text
Rocket Launch Report
Rocket: Falcon 9
Status: SUCCESS
Crew: Neil Armstrong, Buzz Aldrin
Remaining Fuel: 500
```

### 4. Experiment Further
Try modifying `usage-example.ts`:
- Add more crew than allowed.
- Launch with low fuel.
- Observe how validation errors are thrown.

---

## Troubleshooting
If you encounter issues like `Cannot find module` or syntax errors:
- Ensure you’re running **Node.js v22+**.
- Confirm `"type": "module"` is present in `package.json`.
- Use correct import extensions (`.ts` or `.js`).
- Run `npm install` to ensure dependencies are installed.

### Common Pitfalls
- **ESM Import Errors** — If you see an import error, make sure the extension matches (`.ts` when running with TypeScript, `.js` when compiled).
- **Permission Denied** — Verify that Node has permission to execute the file.
- **Incorrect Node Version** — Update Node to version 22 or higher.

---

## Next Steps
After running the examples:
- Adjust `fuelConsumptionRate` to see how it affects `LaunchReport` output.
- Customize crew lists and observe `crewCount` updates.
- Extend the `Rocket` class with new methods like `abortLaunch()` or `statusReport()`.
- Consider adding a visual console report or an API integration for further experimentation.

---

*This tutorial was written as part of a technical writing interview assessment to demonstrate clarity, accuracy, instructional design, and user-centered documentation practices.*

