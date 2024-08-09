Below are some practical examples of how to use the ActronAir Neo Integration within Home Assistant to automate your climate control and enhance home comfort.

## Example 1: Automating Climate Control Based on Time

### Goal:
Automatically set the temperature to 22°C and switch to cooling mode at 6:00 AM every weekday.

### Automation:
```yaml
alias: Morning Climate Control
trigger:
  - platform: time
    at: '06:00:00'
condition:
  - condition: time
    weekday:
      - mon
      - tue
      - wed
      - thu
      - fri
action:
  - service: climate.set_temperature
    target:
      entity_id: climate.actron_air_neo
    data:
      temperature: 22
  - service: climate.set_hvac_mode
    target:
      entity_id: climate.actron_air_neo
    data:
      hvac_mode: cool


# Example 2: Adjusting Fan Speed Based on Indoor Temperature

### Goal:
Increase the fan speed to high if the indoor temperature exceeds 28°C.

### Automation:
```yaml
alias: High Fan Speed on High Temperature
trigger:
  - platform: numeric_state
    entity_id: sensor.actronair_indoor_temperature
    above: 28
action:
  - service: climate.set_fan_mode
    target:
      entity_id: climate.actron_air_neo
    data:
      fan_mode: high