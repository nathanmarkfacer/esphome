# CLAUDE.md - AI Assistant Guide for RideKit

This document provides comprehensive guidance for AI assistants working with the RideKit ESPHome project.

## Project Overview

**RideKit** is an ESPHome-based IoT project that transforms a basic exercise bike into a smart trainer with servo-controlled resistance. The project uses an ESP32-S3 microcontroller to:
- Control magnetic flywheel resistance via servo motor
- Provide physical (rotary encoder) and digital (Home Assistant) control interfaces
- Enable bidirectional state synchronization between hardware and software
- Support future features: cadence sensing, video sync, resistance programs, heart rate monitoring

**Technology Stack:**
- **Platform:** ESP32-S3 DevKitC-1
- **Framework:** ESP-IDF (not Arduino)
- **Build System:** ESPHome CLI
- **Language:** YAML configuration with embedded C++ lambda functions
- **Integration:** Home Assistant via ESPHome API

## Repository Structure

```
/home/user/esphome/
├── ridekit.yaml                    # Main ESPHome configuration entry point
├── README.md                        # Project documentation
├── .gitignore                       # Excludes .esphome/, secrets.yaml, logs
├── .gitattributes                   # Line ending normalization
├── secrets.yaml                     # (Not committed) Wi-Fi credentials
└── ridekit/                         # Modular component directory
    ├── control/                     # Hardware control components
    │   ├── pwm_controller.yaml      # PCA9685 I2C PWM controller (15 lines)
    │   └── flywheel_resistance_servo.yaml  # Servo config (5 lines)
    ├── inputs/                      # Input device configurations
    │   ├── flywheel_resistance_rotary_encoder.yaml  # Physical encoder (27 lines)
    │   ├── flywheel_resistance_slider.yaml  # Digital slider (15 lines)
    │   └── buttons.yaml             # Empty placeholder for future buttons
    ├── sensors/                     # Sensor definitions
    │   ├── flywheel_resistance_sensor_feedback.yaml  # Servo feedback (5 lines)
    │   ├── servo_percent.yaml       # Percentage display (9 lines)
    │   └── cadence.yaml             # Empty placeholder for cadence sensor
    ├── display/                     # Display configurations
    │   └── screen.yaml              # Empty placeholder for future display
    └── ui/                          # User interface definitions
        └── dashboard.yaml           # Home Assistant dashboard (174 lines)
```

## Key Architecture Patterns

### 1. Modular Package System

Each component is isolated in its own YAML file and imported via ESPHome's `packages:` directive in `ridekit.yaml`:

```yaml
packages:
  pwm: !include ridekit/control/pwm_controller.yaml
  flywheel: !include ridekit/control/flywheel_resistance_servo.yaml
  encoder: !include ridekit/inputs/flywheel_resistance_rotary_encoder.yaml
  # ... etc
```

**Convention:** To disable a feature, comment out its package line rather than deleting files.

### 2. Substitution-Based Pin Management

All GPIO pins are defined once in `ridekit.yaml` as substitutions:

```yaml
substitutions:
  flywheel_resistance_rotary_encoder_a_pin: GPIO18
  flywheel_resistance_rotary_encoder_b_pin: GPIO19
  flywheel_resistance_pwm_controller_i2c_sda: GPIO21
  flywheel_resistance_pwm_controller_i2c_scl: GPIO16
  flywheel_resistance_servo_i2c_channel: "0"
```

Components reference these via `${variable_name}` syntax. **Always define new pins as substitutions in ridekit.yaml, never hardcode in component files.**

### 3. Bidirectional State Synchronization (CRITICAL)

The system maintains sync between physical encoder and digital slider:

```yaml
# Encoder updates slider (flywheel_resistance_rotary_encoder.yaml)
on_value:
  then:
    - lambda: |-
        float level = id(resistance_encoder).state / 50.0;
        id(flywheel_resistance_servo).write(level);
        id(flywheel_resistance_slider).publish_state(level);  # Key sync

# Slider updates servo (flywheel_resistance_slider.yaml)
on_value:
  then:
    - lambda: |-
        id(flywheel_resistance_servo).write(x);
```

**Important:** When modifying control logic, ensure both directions remain synchronized.

### 4. Percentage Normalization Pattern

The system uses multiple representations of resistance level:
- **Internal state (slider):** 0.0 - 1.0 (float)
- **User display:** 0% - 100% (integer)
- **Encoder steps:** 0 - 50 (integer)
- **Servo PWM:** 3% - 12% duty cycle (min_level/max_level)

Conversions are handled via template sensors and lambda functions:
```yaml
# servo_percent.yaml
lambda: |-
  return id(flywheel_resistance_slider).state * 100.0;
```

### 5. Template Sensor Pattern

Template sensors derive values from other states:
- `servo_percent.yaml`: Converts 0.0-1.0 to 0-100% for display
- `flywheel_resistance_sensor_feedback.yaml`: Exposes servo state as sensor
- Used extensively for dashboard displays

### 6. Empty Placeholder Files

Intentional 0-byte YAML files mark future development areas:
- `buttons.yaml`: Future physical buttons
- `cadence.yaml`: Future pedal speed sensor
- `screen.yaml`: Future OLED/LCD display

**Convention:** Keep these files; they document planned features and prevent import errors.

## Hardware Configuration

### Current Hardware

| Component | Purpose | Connection |
|-----------|---------|------------|
| ESP32-S3 DevKitC-1 | Main controller | — |
| PCA9685 | I2C PWM controller | SDA: GPIO21, SCL: GPIO16 |
| Hobby servo | Resistance adjustment | Channel 0 (PCA9685) |
| Rotary encoder | Manual control | A: GPIO18, B: GPIO19 |

### Planned Hardware
- Cadence sensor (pedal speed detection)
- Physical buttons (resistance presets)
- Display (OLED/LCD feedback)
- BLE heart rate monitor

**Note:** BLE tracker is already enabled in `ridekit.yaml:41` for future HR monitor support.

## Naming Conventions

### Entity IDs
- **Format:** `snake_case`
- **Examples:** `flywheel_resistance_servo`, `resistance_encoder`, `flywheel_resistance_slider`
- **Scope:** Must be unique across the entire configuration

### Entity Names (Human-Readable)
- **Format:** Title Case with descriptive text
- **Examples:** "Flywheel Resistance Control", "Servo Output (%)", "Flywheel Resistance Adjuster"
- **Purpose:** Displayed in Home Assistant UI

### File Names
- **Format:** `snake_case.yaml`
- **Pattern:** Descriptive of contained component
- **Examples:** `flywheel_resistance_servo.yaml`, `pwm_controller.yaml`

### Substitution Variables
- **Format:** `component_description_property_attribute`
- **Examples:** `flywheel_resistance_rotary_encoder_a_pin`, `flywheel_resistance_pwm_controller_i2c_sda`

## Development Workflows

### Adding a New Component

1. **Create component file** in appropriate `ridekit/` subdirectory
2. **Add substitutions** to `ridekit.yaml` for any GPIO pins or config values
3. **Add package import** to `ridekit.yaml` packages section
4. **Test compilation:** `esphome config ridekit.yaml`
5. **Flash and test** on hardware
6. **Commit with descriptive message**

Example workflow for adding a button:
```yaml
# 1. Create ridekit/inputs/emergency_stop_button.yaml
binary_sensor:
  - platform: gpio
    pin:
      number: ${emergency_stop_button_pin}
      mode: INPUT_PULLUP
      inverted: true
    name: "Emergency Stop"
    id: emergency_stop
    on_press:
      - servo.write:
          id: flywheel_resistance_servo
          level: 0.0

# 2. Add substitution to ridekit.yaml
substitutions:
  emergency_stop_button_pin: GPIO12

# 3. Add package to ridekit.yaml
packages:
  emergency_stop: !include ridekit/inputs/emergency_stop_button.yaml
```

### Modifying Existing Components

1. **Read the component file** to understand current implementation
2. **Check for dependencies** - search for component ID usage across files
3. **Preserve state synchronization** - ensure encoder/slider/servo stay in sync
4. **Test incrementally** - validate after each change
5. **Check logs** for runtime errors: `esphome logs ridekit.yaml`

### Adding Dashboard Elements

Dashboard configuration is in `ridekit/ui/dashboard.yaml` (174 lines). It uses Home Assistant's `type: sections` layout.

**Pattern for preset buttons:**
```yaml
- type: button
  name: "50%"
  tap_action:
    action: call-service
    service: number.set_value
    target:
      entity_id: number.ridekit_flywheel_resistance_control
    data:
      value: 0.5  # Note: 0.0-1.0 range, not 0-100
```

**Important:** Button values use 0.0-1.0 range (slider's internal state), not percentage.

## ESPHome-Specific Guidelines

### Lambda Functions

ESPHome uses C++ lambda expressions for custom logic:

```yaml
lambda: |-
  float level = id(resistance_encoder).state / 50.0;
  id(flywheel_resistance_servo).write(level);
  id(flywheel_resistance_slider).publish_state(level);
```

**Key points:**
- Access components via `id(component_id)`
- Use `ESP_LOGI()`, `ESP_LOGW()`, or `logger.log()` for debugging
- Return values for template sensors
- Use `.state` to read sensor values
- Use `.publish_state()` to update sensors
- Use `.write()` for outputs

### Common ESPHome Patterns

**Accessing component state:**
```cpp
float current_value = id(flywheel_resistance_slider).state;
int encoder_position = id(resistance_encoder).state;
```

**Publishing sensor updates:**
```cpp
id(servo_percent_sensor).publish_state(percentage);
```

**Controlling outputs:**
```cpp
id(flywheel_resistance_servo).write(0.5);  // 50% position
```

**Logging:**
```yaml
- logger.log:
    format: "Encoder changed to: %d"
    args: [ 'id(resistance_encoder).state' ]
```

### Validation and Building

**Validate configuration:**
```bash
esphome config ridekit.yaml
```

**Compile firmware:**
```bash
esphome compile ridekit.yaml
```

**Upload to device:**
```bash
esphome upload ridekit.yaml
```

**Monitor logs:**
```bash
esphome logs ridekit.yaml
```

**OTA update (device must be on network):**
```bash
esphome run ridekit.yaml
```

## Common Tasks

### Change Servo Range

Edit `ridekit/control/flywheel_resistance_servo.yaml`:
```yaml
servo:
  - id: flywheel_resistance_servo
    output: pca9685_output_0
    min_level: 3%    # Adjust these values
    max_level: 12%   # based on physical servo limits
```

Test incrementally to avoid mechanical damage.

### Adjust Encoder Sensitivity

Edit `ridekit/inputs/flywheel_resistance_rotary_encoder.yaml`:
```yaml
rotary_encoder:
  - platform: rotary_encoder
    id: resistance_encoder
    min_value: 0
    max_value: 50    # Change to 100 for finer control (0-100 steps)
```

Also update conversion lambda to match new range.

### Add New Dashboard Preset

Edit `ridekit/ui/dashboard.yaml`, add button to grid:
```yaml
- type: button
  name: "75%"
  tap_action:
    action: call-service
    service: number.set_value
    target:
      entity_id: number.ridekit_flywheel_resistance_control
    data:
      value: 0.75
```

### Change Wi-Fi Credentials

Edit `secrets.yaml` (not committed to git):
```yaml
wifi_ssid: "YourNetworkName"
wifi_password: "YourPassword"
```

Then upload new config via USB or existing OTA connection.

### Enable Debug Logging

Edit `ridekit.yaml`:
```yaml
logger:
  level: DEBUG  # Change from INFO to DEBUG
```

**Warning:** DEBUG level is verbose; revert to INFO after troubleshooting.

## Important Files Reference

### ridekit.yaml (68 lines)
**Purpose:** Main configuration entry point
**Key sections:**
- Lines 1-13: Hardware documentation header
- Lines 14-42: Core ESPHome config (device, Wi-Fi, API, OTA)
- Lines 43-54: Pin substitutions
- Lines 57-66: Package imports

**When to edit:**
- Adding new GPIO pins
- Changing device name or board type
- Adding new component packages
- Modifying Wi-Fi/API settings

### ridekit/control/pwm_controller.yaml (15 lines)
**Purpose:** Configures PCA9685 I2C PWM expander
**Configuration:**
- I2C address: 0x40
- Frequency: 50Hz (standard for servos)
- Channels: 0-15 available (currently using channel 0)

**When to edit:**
- Adding more servos (use different channels)
- Changing I2C address (if hardware conflict)

### ridekit/control/flywheel_resistance_servo.yaml (5 lines)
**Purpose:** Defines servo output characteristics
**Critical parameters:**
- `min_level: 3%`: Minimum PWM duty cycle
- `max_level: 12%`: Maximum PWM duty cycle

**When to edit:**
- Calibrating servo range for mechanical limits
- Swapping servo models with different PWM requirements

### ridekit/inputs/flywheel_resistance_rotary_encoder.yaml (27 lines)
**Purpose:** Physical rotary encoder input
**Key features:**
- 50-step resolution (0-50 range)
- Publishes to slider for sync
- Updates servo directly

**When to edit:**
- Changing encoder pins
- Adjusting step resolution
- Modifying sync behavior

### ridekit/inputs/flywheel_resistance_slider.yaml (15 lines)
**Purpose:** Home Assistant number entity for digital control
**Configuration:**
- Range: 0.0 - 1.0
- Step: 0.01 (1% increments)
- Mode: slider (can be changed to box)

**When to edit:**
- Changing control precision (step size)
- Modifying UI appearance (mode)

### ridekit/sensors/servo_percent.yaml (9 lines)
**Purpose:** Template sensor displaying resistance as percentage
**Calculation:** `slider_state * 100.0`
**Update trigger:** When slider changes

**When to edit:**
- Changing display format
- Adding additional calculated sensors

### ridekit/ui/dashboard.yaml (174 lines)
**Purpose:** Home Assistant dashboard configuration
**Sections:**
1. Gauge display (resistance %)
2. Preset buttons (0%, 10%, 20%...100%)
3. Program controls

**When to edit:**
- Adding/removing preset buttons
- Changing dashboard layout
- Adding new program controls

## Testing Approach

This project follows an **iterative hardware testing** approach:

1. **Validation:** `esphome config ridekit.yaml` checks YAML syntax
2. **Compilation:** `esphome compile ridekit.yaml` builds firmware
3. **Flashing:** Upload to physical hardware via USB or OTA
4. **Runtime Testing:** Use Home Assistant UI and physical encoder
5. **Log Monitoring:** `esphome logs ridekit.yaml` for debugging

**No formal unit tests** - this is standard for ESPHome projects.

### Debugging Workflow

1. **Check compilation errors:** Review ESPHome CLI output
2. **Monitor runtime logs:** Look for ERROR/WARN messages
3. **Test state sync:** Verify encoder and slider stay synchronized
4. **Verify servo movement:** Ensure mechanical resistance changes
5. **Check Home Assistant:** Confirm entities appear and respond

### Common Issues

**Servo not moving:**
- Check I2C connections (SDA/SCL)
- Verify PCA9685 address (0x40)
- Confirm servo channel (0)
- Test servo power supply

**Encoder not responding:**
- Verify GPIO pins (18, 19)
- Check encoder wiring (A, B, GND)
- Monitor logs for state changes

**State desync between encoder and slider:**
- Review lambda functions in both components
- Ensure `publish_state()` is called
- Check for conflicting `on_value` triggers

**Home Assistant entities missing:**
- Verify ESPHome API connection
- Check entity naming conventions
- Restart Home Assistant core

## Git Workflow

### Branch Naming
- Feature branches: `claude/claude-md-*` (auto-generated for AI sessions)
- Current branch: `claude/claude-md-mi0c7z904spdrb35-011BiHZUywYgPeMgAYVYSrQG`

### Commit Style
- **Format:** Imperative mood ("Add feature" not "Added feature")
- **Recent examples:**
  - "Clean dashboard. Working state"
  - "Added dashboard UI. Changed display to %"
  - "Mods to dash"

### Commit Guidelines for AI Assistants
1. **Group related changes** - Don't commit each file separately
2. **Write clear messages** - Describe the "why" not the "what"
3. **Test before committing** - Ensure configuration validates
4. **Push to correct branch** - Always use designated Claude branch

### Files to Never Commit
- `secrets.yaml` - Contains Wi-Fi credentials
- `.esphome/` - Build artifacts
- `*.log` - Log files
- `__pycache__/` - Python cache
- `.vscode/` - Editor settings

(These are already in `.gitignore`)

## State Flow Architecture

Understanding the data flow is critical for modifications:

```
┌─────────────────┐
│ Physical Encoder│
│   (GPIO 18/19)  │
└────────┬────────┘
         │ Rotation detected
         ▼
┌─────────────────────────┐
│ Rotary Encoder Component│
│   (0-50 steps)          │
└────────┬────────────────┘
         │
         ├─────────────────────────┐
         │                         │
         ▼                         ▼
┌────────────────┐        ┌──────────────────┐
│ Servo Component│        │ Slider Component │
│   (write 0-1)  │        │ (publish_state)  │
└────────┬───────┘        └────────┬─────────┘
         │                         │
         │                         ├──────────────┐
         │                         │              │
         │                         ▼              ▼
         │                ┌─────────────┐  ┌────────────┐
         │                │ Servo %     │  │ Feedback   │
         │                │ Sensor      │  │ Sensor     │
         │                └─────────────┘  └────────────┘
         │                         │
         │                         ▼
         │                ┌──────────────────┐
         │                │ Home Assistant   │
         │                │ Dashboard        │
         │                └────────┬─────────┘
         │                         │
         │                         │ User clicks preset
         │                         ▼
         │                ┌──────────────────┐
         │                │ number.set_value │
         │                └────────┬─────────┘
         │                         │
         └─────────────────────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │ Physical movement│
                          │ (servo adjusts   │
                          │  magnetic brake) │
                          └──────────────────┘
```

**Key insight:** Both encoder and Home Assistant can control the servo, and both paths update the slider state to maintain synchronization.

## Future Development Areas

Based on placeholder files and README, planned features include:

### 1. Cadence Sensing (`ridekit/sensors/cadence.yaml`)
- Detect pedal rotation speed
- Use for video playback sync
- GPIO assignment: TBD
- **Suggested approach:** Hall effect sensor or reed switch

### 2. Physical Buttons (`ridekit/inputs/buttons.yaml`)
- Resistance increment/decrement
- Preset selections
- Emergency stop
- **Suggested GPIOs:** 12, 13 (commented in ridekit.yaml:48-49)

### 3. Display Output (`ridekit/display/screen.yaml`)
- OLED/LCD for local feedback
- Show resistance %, cadence, time
- **Suggested:** SSD1306 OLED via I2C

### 4. Heart Rate Monitor
- BLE tracker already enabled (`ridekit.yaml:41`)
- Integration with Polar/Wahoo/Garmin chest straps
- Display in Home Assistant

### 5. Resistance Programs
- Terrain simulation (hills, intervals)
- Integration with video playback
- Script automation in Home Assistant

## Home Assistant Integration

### Entity Naming Pattern
ESPHome entities auto-prefix with device name:
- Device: `ridekit`
- Entity: `flywheel_resistance_control`
- Full ID: `number.ridekit_flywheel_resistance_control`

### Available Entities
- `number.ridekit_flywheel_resistance_control` - Main slider (0.0-1.0)
- `sensor.ridekit_servo_output_percent` - Display percentage
- `sensor.ridekit_servo_feedback` - Raw servo value
- Additional entities from dashboard scripts

### Service Calls
```yaml
service: number.set_value
target:
  entity_id: number.ridekit_flywheel_resistance_control
data:
  value: 0.5  # 50% resistance
```

### API Configuration
- **Protocol:** ESPHome native API (encrypted)
- **Port:** 6053 (default)
- **Discovery:** Automatic via mDNS
- **Encryption key:** Auto-generated on first compile

## Best Practices for AI Assistants

### Before Making Changes
1. **Read relevant component files** - Understand current implementation
2. **Check dependencies** - Search for ID usage across files
3. **Validate assumptions** - Don't assume standard Arduino pin mappings (ESP-IDF is different)
4. **Review state flow** - Ensure changes won't break synchronization

### When Writing Code
1. **Use substitutions for pins** - Never hardcode GPIO numbers
2. **Maintain naming conventions** - Follow snake_case for IDs, Title Case for names
3. **Preserve sync logic** - Don't break encoder/slider bidirectional updates
4. **Add logging strategically** - Use `logger.log` for debugging complex lambdas
5. **Comment hardware connections** - Document pin assignments and physical setup

### Testing Checklist
- [ ] Configuration validates (`esphome config ridekit.yaml`)
- [ ] Compilation succeeds (`esphome compile ridekit.yaml`)
- [ ] Physical encoder controls servo
- [ ] Home Assistant slider controls servo
- [ ] Both controls update percentage display
- [ ] No errors in logs (`esphome logs ridekit.yaml`)

### Common Pitfalls to Avoid
1. **Don't break state sync** - Always update both servo and slider
2. **Don't mix percentage representations** - Track 0-1 vs 0-100 vs 0-50 ranges
3. **Don't hardcode values** - Use substitutions for configurability
4. **Don't skip validation** - Always run `esphome config` before committing
5. **Don't assume Arduino** - This uses ESP-IDF framework (different pin handling)
6. **Don't delete placeholder files** - They document future features

### Communication Best Practices
- Explain percentage conversion math when modifying
- Warn about mechanical limits when changing servo range
- Clarify which representation (0-1, 0-100, etc.) you're using
- Document new substitutions added to ridekit.yaml
- Note any breaking changes to Home Assistant entity names

## Quick Reference

### File Locations
- **Main config:** `/home/user/esphome/ridekit.yaml`
- **Components:** `/home/user/esphome/ridekit/`
- **Secrets:** `/home/user/esphome/secrets.yaml` (not committed)

### Key Component IDs
- `flywheel_resistance_servo` - Servo output
- `resistance_encoder` - Rotary encoder
- `flywheel_resistance_slider` - Home Assistant number entity
- `servo_percent_sensor` - Percentage display sensor

### GPIO Mapping
- GPIO18, GPIO19: Rotary encoder (A, B)
- GPIO21: I2C SDA (PCA9685)
- GPIO16: I2C SCL (PCA9685)
- GPIO12, GPIO13: Reserved for buttons (commented)

### Value Ranges
- **Slider internal:** 0.0 - 1.0 (float)
- **Percentage display:** 0 - 100 (integer)
- **Encoder steps:** 0 - 50 (integer)
- **Servo PWM:** 3% - 12% (duty cycle)

### Build Commands
```bash
esphome config ridekit.yaml    # Validate
esphome compile ridekit.yaml   # Build
esphome upload ridekit.yaml    # Flash via USB
esphome run ridekit.yaml       # Flash via OTA
esphome logs ridekit.yaml      # Monitor output
```

## Conclusion

RideKit is a well-structured ESPHome project with clear separation of concerns, bidirectional state synchronization, and room for expansion. The modular architecture makes it easy to add new features without disrupting existing functionality.

**Key success factors:**
- Respect the state synchronization pattern
- Use substitutions for all configuration values
- Maintain percentage conversion consistency
- Test on hardware iteratively
- Document hardware connections clearly

When in doubt, examine existing component files for patterns, and always validate configuration before committing changes.
