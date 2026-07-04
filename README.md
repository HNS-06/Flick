<<<<<<< HEAD
# Flick
=======
# Gyro Remote Control - Complete Implementation Guide

## Project Overview

**Gyro Remote Control** is a sophisticated gesture-based remote control system that uses a smartphone's gyroscope to control a computer cursor and perform actions via intuitive hand gestures. This project implements a complete solution with two main components:

- **Phone App**: Flutter Android application for gesture detection and sensor data streaming
- **Laptop Daemon**: Python service for receiving WebSocket commands and injecting OS input

## Architecture Diagram

```
Phone App (Flutter)
├── Sensors: Gyroscope + Accelerometer
├── Modes: Cursor (60Hz) + Gesture Detection
├── Protocol: WebSocket Client
├── UI: Connection Screen + Calibration + Controls
└── Testing: Autonomous Browser Loop

↓ mDNS + WebSocket

Protocol Contract (Shared)
├── protocol/spec.md - JSON Schema (Single Source of Truth)
├── Message Types: cursor_delta, gesture_event, calibrate, ack
└── Security: Shared Secret Token Auth

↓ WebSocket Server

Laptop Daemon (Python)
├── Input Injection: ydotool (Wayland) / xdotool (X11)
├── Auth: ~/.config/gyro-remote/pairing_secret
├── Mapping: JSON gesture-to-action config
├── systemd: User Service
└── Audit: Input event logging
```

## Quick Start Guide

### Prerequisites

**Phone App Dependencies:**
- Flutter 3.19.6+ (Android SDK 21+)
- Dart SDK
- sensors_plus package
- flutter_web_plugins

**Laptop Daemon Dependencies:**
- Python 3.8+
- websockets library
- ydotool (Wayland) or xdotool (X11)
- systemd (Linux Mint)

### Installation Steps

#### 1. Clone the Repository
```bash
git clone https://github.com/HNS-06/Flick.git
cd Flick
```

#### 2. Setup Phone App
```bash
cd phone-app
# Install Flutter dependencies
flutter pub get
# Configure for your development build
```

#### 3. Setup Laptop Daemon
```bash
cd laptop-daemon
# Create virtual environment
python -m venv venv
# Install Python dependencies
pip install websockets pyyaml
```

#### 4. Initial Setup
1. **Phone App Setup:**
   - Enter IP:Port manually or use mDNS discovery
   - First pairing generates shared secret
   - Secret auto-saved to `~/.config/gyro-remote/pairing_secret`

2. **Daemon Setup:**
   ```bash
   # First run generates pairing secret
   python daemon.py --pair
   # Follow prompts to complete pairing
   ```

#### 5. Start Services
```bash
# Phone App (Android Studio or Terminal)
flutter run

# Laptop Daemon
python daemon.py --daemon
```

## Key Features

### Phone App Features

#### 🎯 **Dual Mode Operation**

**Cursor Mode (60Hz Streams)**
- High-frequency gyroscopic delta updates
- Deadzone filtering for precision
- Sensitivity slider control
- Complementary filter for drift correction

**Gesture Mode (200ms Windows)**
- Flick gestures: Left/Right (workspace switching)
- Twist gesture: Volume control
- Jerk gesture: Play/Pause media
- 200ms buffer windows with threshold detection

#### ⚡ **Technical Highlights**

- **Filter Architecture:** Complementary filter (gyro + accelerometer) instead of raw integration
- **Drift Compensation:** Real-time gyro bias calibration
- **Connection Options:** Manual IP entry + mDNS discovery
- **Calibration:** Zero gyro bias when phone is held flat

### Daemon Features

#### 🔐 **Security**
- Shared secret authentication (first-time pairing)
- Secret stored securely in `~/.config/gyro-remote/`
- Message validation against protocol schema

#### 🖱️ **Input Mapping**
```json
{
  "flick_left": "workspace_switch_left",
  "flick_right": "workspace_switch_right",
  "twist": "volume_toggle",
  "jerk": "play_pause",
  "custom_gesture": "your_custom_action"
}
```

#### 🛡️ **Safety & Monitoring**
- Plan-Review-Execute mode for safety
- All input injection events logged
- Terminal policy set to "Agent Decides"
- Permission validation before input injection

## Technical Specifications

### Message Protocol (WebSocket)

#### Message Types

| Type | Description | Required Fields |
|------|-------------|----------------|
| `cursor_delta` | Relative mouse movement | `dx`, `dy` (pixels) |
| `gesture_event` | Discrete gesture detection | `gesture`, `confidence` |
| `calibrate` | Zero gyro bias command | None |
| `ack` | Message acknowledgment | `message_id`, `status` |

#### Example Message Format
```json
{
  "type": "cursor_delta",
  "timestamp": 1703123456789,
  "device_id": "phone_001",
  "cursor_delta": {
    "dx": 15.2,
    "dy": -8.7,
    "sensitivity": 1.5
  }
}
```

### Performance Requirements

- **Update Rate:** 60Hz cursor updates
- **Detection Window:** 200ms for gesture detection
- **Filter:** Complementary filter for drift correction
- **Battery:** Optimized sensor sampling

### System Integration

#### Flutter App Structure
```
phone-app/lib/
├── core/
│   ├── models/      # Data models
│   ├── protocols/   # Protocol definitions
│   └── utils/       # Common utilities
├── features/
│   ├── connection/  # Connection management
│   ├── sensors/     # Sensor integration
│   ├── cursor/      # Cursor control
│   └── gestures/    # Gesture detection
├── ui/
│   ├── screens/     # All UI screens
│   └── widgets/     # Reusable components
└── services/        # Background services
```

#### Daemon Structure
```
laptop-daemon/src/
├── auth/           # Authentication
├── input/          # Input injection
├── protocol/       # WebSocket protocol
├── services/       # Background services
├── utils/          # Common utilities
└── config/         # Configuration management
```

## Development Workflow

### Phase 1: Protocol Contract (✅ Complete)
- Manual specification in `protocol/spec.md`
- JSON Schema validation
- Both components must adhere to same format

### Phase 2: Agent Implementation

#### Agent 1 - Phone App (Autopilot Mode)
- **Approach:** Fast, low-risk implementation
- **Mode:** Autopilot - can proceed with confidence
- **Review:** Easy to eyeball-verify

#### Agent 2 - Laptop Daemon (Plan-Review-Execute)
- **Approach:** Safety-critical, requires review
- **Mode:** Plan-Review-Execute - propose plans first
- **Safety:** Flags safety concerns before touching OS layer

### Phase 3: Browser Testing Loop

1. **Code Generation:** Agent writes code in editor
2. **App Launch:** Terminal launches Flutter app
3. **Browser Verification:** 
   - mDNS discovery for app discovery
   - WebSocket connection establishment
   - Protocol message testing
   - UI interaction validation
4. **Walkthrough Artifact:** Evidence package with screenshots

## Development Workflow Details

### Browser Testing Process

#### 1. Test Setup
- Phone App launches on development device/emulator
- LAN IP address captured
- Browser automation configured

#### 2. Connection Testing
```bash
# Discover app via mDNS
browser scan gyroscope_phone.local

# Connect and test
browser connect ws://192.168.1.XX:8080
```

#### 3. Protocol Validation
```javascript
// Test cursor_delta message
cursor_delta.send({
  dx: 10,
  dy: -5,
  sensitivity: 1.0
});

// Test gesture_event message
gesture_event.send({
  gesture: "flick_right",
  confidence: 0.95,
  data: { velocity: 2.3 }
});
```

### Automation Tools

#### Browser Testing Stack
- **Discovery:** mDNS/Bonjour scanning
- **Connection:** WebSocket client
- **Automation:** Protocol message injection
- **Validation:** Screenshot capture + comparison

#### Test Commands
```bash
# Run all browser tests
npm run test:browser:all

# Run specific test scenarios
npm run test:browser:cursor
npm run test:browser:gestures

# Generate walkthrough artifact
npm run generate:walkthrough
```

## Configuration

### Phone App Configuration

#### pubspec.yaml Settings
```yaml
flutter:
  uses-material-design: true
  generate: true
  
android:
  uses-material-design: true
```

#### App Configuration Options
- **Sensitivity Range:** 0.1x to 5.0x
- **Deadzone Size:** 1-20 pixels
- **Filter Coefficient:** 0.98 (gyro bias correction)
- **Update Rate:** 60Hz (configurable)

### Daemon Configuration

#### Configuration Directory
```
~/.config/gyro-remote/
├── pairing_secret    # Shared secret for auth
├── gesture_mapping.json  # Action mapping
├── config.json      # Daemon settings
└── logs/            # Event logs
```

## Testing & Validation

### Test Coverage

#### Automated Tests
```bash
# Flutter tests
cd phone-app
flutter test --coverage

# Python tests
cd laptop-daemon
source venv/bin/activate
pytest --cov=src
```

#### Manual Validation
1. **Connection Test**
   - mDNS discovery functionality
   - WebSocket handshake completion
   - Message serialization/deserialization

2. **Sensor Validation**
   - Gyroscope data accuracy
   - Accelerometer integration
   - Deadzone filtering effectiveness

3. **Gesture Detection**
   - Flick detection accuracy
   - Twist recognition
   - Jerk detection sensitivity

## Security Considerations

### Authentication

#### Pairing Process
1. **Initial Setup:** Phone app generates pairing secret
2. **Daemon Registration:** Python daemon requests pairing
3. **Secret Storage:** Both components store identical secret
4. **Validation:** Every WebSocket message includes signature

### Safety Measures

#### Input Injection Safety
- **Rate Limiting:** Max 150 input events/second
- **Exit Verification:** Requires confirmation for destructive actions
- **Permission Checks:** Validates user permissions before injection
- **Logging:** All events recorded for audit trail

## Contributing Guidelines

### Development Setup

#### Prerequisites
```bash
node --version >= 18.0.0
docker --version >= 20.0.0
python --version >= 3.8
docker-compose --version
```

### Code Quality Standards

#### Flutter App
- **Analysis:** dart analyze
- **Formatting:** dart format
- **Testing:** flutter test
- **Build:** flutter build apk/ios

#### Python Daemon
- **Analysis:** flake8, mypy
- **Testing:** pytest with coverage
- **Formatting:** black
- **Security:** bandit

### Pull Request Process

1. **Base:** `master` branch
2. **Branch Naming:** `feature/` or `fix/` prefixes
3. **Commit Message:** Conventional Commits format
4. **Tests:** All automated tests pass
5. **Reviews:** Minimum 2 approvals required
6. **Merge:** Squash merge strategy

## Support & Resources

### Documentation
- **README.md** - This guide
- **BROWSER_TESTING.md** - Phone app testing workflow
- **API Reference** - Generated from protocol spec

### Community
- **GitHub Issues:** Bug reports and feature requests
- **Discussions:** Architecture and design decisions
- **Contributing:** Code contributions and improvements

### Technical Support

#### Troubleshooting
```
# Common issues and solutions

1. Connection Failed:
   - Check firewall settings
   - Verify LAN connectivity
   - Restart daemon and app

2. Gesture Recognition:
   - Ensure phone is held flat during calibration
   - Adjust sensitivity slider
   - Check gesture detection thresholds

3. Permission Errors:
   - Linux Mint: Run with appropriate permissions
   - Android: Check sensor permissions
```

## License

This project is licensed under the MIT License.

>>>>>>> master
