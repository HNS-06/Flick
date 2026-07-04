# Gyro Remote Control Protocol

Shared protocol specification between phone app and daemon.

## Overview

The protocol directory contains the single source of truth for the WebSocket message schema used by both the phone app and daemon. This prevents integration hell by ensuring both components use the same message format.

## Files

- **spec.md**: JSON Schema for all WebSocket message types

## Usage

Both the phone app and daemon read from this file to ensure protocol compliance:

- Phone app validates outgoing messages conform to schema
- Daemon parses incoming messages and validates structure

## Message Types

1. **cursor_delta**: Relative mouse movement with optional sensitivity
2. **gesture_event**: Discrete gesture detection with confidence score
3. **calibrate**: Command to zero gyro bias
4. **ack**: Message acknowledgment with status/error

## Notes

This file should never be modified by agents. If changes are needed, one agent must propose a breaking change plan, and both agents must approve before implementing.
