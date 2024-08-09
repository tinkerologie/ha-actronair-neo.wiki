This section covers how to configure the ActronAir Neo Integration in Home Assistant after installation.

## Adding the Integration

1. **Navigate to Integrations**:
   - In Home Assistant, go to **Configuration > Integrations**.

2. **Add the ActronAir Neo Integration**:
   - Click on the “+ ADD INTEGRATION” button at the bottom right.
   - Search for “ActronAir Neo” in the list and select it.

3. **Enter Your Credentials**:
   - You will be prompted to enter your ActronAir Neo **username** and **password**. Make sure these are the same credentials you use for the ActronAir Neo mobile app.

4. **Set the Refresh Interval**:
   - You can set the refresh interval (in seconds) which determines how often the integration should poll the ActronAir Neo API for updates.

5. **Complete Setup**:
   - Follow the prompts to complete the setup. Once done, your ActronAir Neo system will appear as a new integration in Home Assistant.

## Adjusting Settings

### Refresh Interval

- **What It Does**: Controls how frequently the integration fetches updates from the ActronAir Neo API.
- **Default Value**: 60 seconds.
- **How to Adjust**:
  - Go to the ActronAir Neo integration in Home Assistant.
  - Click on the “Options” link and adjust the **Refresh Interval** as needed.

### Available Entities

- **Climate Entity**: This entity allows you to control the main functions of your ActronAir Neo system, including mode, temperature, and fan speed.
- **Sensor Entities**: Temperature and humidity readings are available as sensor entities, allowing you to monitor conditions in your home.

### Example Configurations

- **Example 1**: Setting a low refresh interval for more frequent updates.
- **Example 2**: Adjusting the fan speed through automation.

---