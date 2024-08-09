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