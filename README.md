# Gyro Remote Control - Main Project

This project implements a gyroscope-based remote control system using two components:

## Project Overview

**Components:**

1. **Phone App (Agent 1)** - Flutter Android app for gyroscope-based remote control
   - Location: `phone-app/`
   - Mode: Autopilot mode (fast, low-risk implementation)
   - Features: Cursor mode (60Hz), Gesture mode, Complementary filter, mDNS discovery, calibration

2. **Laptop Daemon (Agent 2)** - Python daemon for input injection
   - Location: `laptop-daemon/` 
   - Mode: Plan-Review-Execute (safety-critical, due to OS input layer)
   - Features: WebSocket server, ydotool/xdotool integration, systemd service, JSON mapping

3. **Shared Protocol (protocol/)** - Single source of truth for WebSocket message schema
   - Location: `protocol/spec.md`
   - Purpose: Ensures both components use identical message formats

## Architecture Principles

- **Brain Directory**: `.gemini/antigravity/brain/` serves as persistent knowledge base for both agents
- **No Breaking Changes**: Protocol contract must be approved by both agents before modification
- **Safety-First**: Daemon touches OS input layer - requires Plan-Review-Execute mode
- **Browser Testing**: Agents use autonomous browser testing loop for verification

## Implementation Process

1. ✅ **Step 1 - Protocol Contract Written**: Manual spec.md created in `protocol/`
2. **Step 2 - Autonomy Mode per Component**: Defined above
3. **Step 3 - Browser Testing Loop**: Ready for agents to implement
4. **Step 4 - Master Prompts**: Provided in each workspace README.md
5. **Step 5 - Terminal Policy**: Ready for Agent 2

## Next Steps

Agent 1 (phone-app) should now:
1. Read `protocol/README.md` and `phone-app/README.md`
2. Produce implementation plan for Flutter app
3. Wait for human approval before writing code

Agent 2 (laptop-daemon) should:
1. Read `protocol/README.md` and `laptop-daemon/README.md`
2. Produce implementation plan for Python daemon (flag safety concerns)
3. Wait for human approval before writing code

## Files Created

- `protocol/spec.md` - JSON Schema for WebSocket messages
- `phone-app/README.md` - Agent 1 master prompt and requirements
- `laptop-daemon/README.md` - Agent 2 master prompt and requirements
- `protocol/README.md` - Protocol documentation

Both agents should read their respective README files before starting work.
