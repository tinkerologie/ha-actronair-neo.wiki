

This section provides details on all entities created by the ActronAir Neo Integration, including their functionality and how they can be used within Home Assistant.

## Climate Entity

### `climate.actron_air_neo`
- **Description**: The primary control entity for your ActronAir Neo system.
- **Supported Features**:
  - **Modes**: Heat, Cool, Fan Only, Auto, Off.
  - **Fan Speeds**: Low, Medium, High, Auto.
  - **Temperature Control**: Set the desired temperature.
- **Usage**: Control this entity directly from the Home Assistant dashboard, or use it within automations to manage your home's climate.

## Sensor Entities

### `sensor.actronair_indoor_temperature`
- **Description**: Provides the current indoor temperature as reported by the ActronAir Neo system.
- **Usage**: Monitor this value to maintain comfort, or trigger automations based on temperature changes.

### `sensor.actronair_indoor_humidity`
- **Description**: Provides the current indoor humidity level.
- **Usage**: Useful for monitoring indoor air quality and triggering humidifiers or dehumidifiers via automations.

### `sensor.actronair_outdoor_temperature`
- **Description**: Displays the outdoor temperature as detected by the ActronAir Neo system.
- **Usage**: Helps in adjusting indoor settings based on outdoor conditions, or simply for monitoring.

## Switch Entities

### `switch.actronair_zone_<zone_name>`
- **Description**: Controls the individual zones in your ActronAir system (e.g., turn on/off cooling or heating for specific zones).
- **Usage**: Automate the activation of different zones based on occupancy or time of day.

## Services

### `force_update`
- **Description**: Forces an immediate update of all data from the ActronAir Neo system.
- **Usage**: Useful if you need to synchronize the latest data without waiting for the next scheduled refresh interval.

---