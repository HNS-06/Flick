# Browser Testing Loop Documentation

This document explains how the phone app component uses Antigravity's browser testing loop for verification and validation.

## Overview

Antigravity's browser testing loop allows agents to autonomously execute tasks across the editor, terminal, and browser - writing code, launching the app, then using the browser to test and verify the feature works, without requiring synchronous babysitting.

## Phone App Testing Workflow

1. **Code Generation**: Agent writes Flutter code in the editor
2. **App Launch**: Agent uses terminal to launch the Flutter app (e.g., `flutter run`)
3. **Browser Verification**: Agent uses browser to:
   - Scan for running app (mDNS discovery)
   - Connect via WebSocket
   - Simulate gesture events
   - Verify sensor data processing
   - Validate UI interaction flow
4. **Iterative Refinement**: Logs are monitored for handshake failures, with automatic iteration if issues occur
5. **Walkthrough Artifact**: Final visual receipt containing:
   - Task list completion status
   - File changes diff
   - Screenshots of running application
   - Verification results

## WebSocket Testing Protocol

1. **Connection Establishment**: Browser scans LAN for app
2. **Authentication**: Shared secret token exchange
3. **Message Flow**: Exchange valid WebSocket messages per protocol/spec.md:
   - Send `cursor_delta` → Verify correct processing
   - Send `gesture_event` → Verify gesture detection
   - Send `calibrate` → Verify bias zeroing
   - Verify `ack` responses
4. **Performance**: Validate 60Hz cursor updates
5. **UI Verification**: Check connection screen, controls, displays

## Browser Automation Tools

The phone-app workspace should configure browser automation with:
- mDNS discovery scanning for automatic connection
- WebSocket client for real-time testing
- UI element locator for connection screens
- Gesture simulation for testing
- Screenshot capture for verification

## Expected Browser Testing Tasks

1. Launch Flutter app and capture port
2. Browse LAN for running instances via mDNS
3. Establish WebSocket connection
4. Send protocol-compliant test messages
5. Verify server-side processing
6. Test all UI interaction flows:
   - Connection screen (IP:port entry)
   - mDNS discovery
   - Sensitivity slider
   - Deadzone filter
   - Gesture mode toggle
   - Calibration button
7. Generate walkthrough artifact for review

## Success Criteria

Testing is successful when:
- App runs and connects via WebSocket
- All message types are processed correctly
- UI elements respond appropriately
- Sensor data is processed correctly (60Hz cursor updates, gesture detection)
- Walkthrough artifact is generated with evidence
- All requirements from protocol/spec.md are met
