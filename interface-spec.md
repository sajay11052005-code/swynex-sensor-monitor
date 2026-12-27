# Sensor Monitor - Interface Specification

## 1. Project Overview
Project: Simulated Sensor Monitor
Task: SWYNEX Task 1 - Define Interfaces

The project defines virtual interfaces for voltage, current and temperature sensors.

## 2. Sensor Interface

### Voltage Sensor
- Sensor name: voltage
- Measurement unit: Volt (V)
- Data type: Numeric

### Current Sensor
- Sensor name: current
- Measurement unit: Ampere (A)
- Data type: Numeric

### Temperature Sensor
- Sensor name: temperature
- Measurement unit: Degree Celsius (°C)
- Data type: Numeric

## 3. Input Data Fields

| Field | Description |
|---|---|
| sample_id | Unique sample identifier |
| timestamp | Date and time in ISO 8601 UTC format |
| sensor | Sensor type |
| value | Measured sensor value |
| threshold | Comparison limit |
| status | Record status |

## 4. Assumptions
- Voltage is measured in volts.
- Current is measured in amperes.
- Temperature is measured in degrees Celsius.
- Threshold uses the same unit as the sensor value.
- Supported sensor types are voltage, current and temperature.
- Supported statuses are open, pending and closed.
- Missing required fields must not be silently replaced.

## 5. Validation Requirements
Three cases will be tested:
1. Normal valid input.
2. Empty or missing required input.
3. Invalid sensor type.

Expected and observed results will be documented separately.

## 6. Limitations
- All readings are simulated.
- No physical sensors are connected.
- Units are project assumptions because the supplied guide does not specify them.

## 7. Conclusion
This specification defines the virtual sensor types, measurement units, input fields and validation requirements for the simulated Sensor Monitor project.
