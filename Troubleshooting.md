This section provides solutions to common issues encountered with the ActronAir Neo Integration. If you continue to experience problems, please report them on the [GitHub Issues page](https://github.com/domalab/ha-actronair-neo/issues).

## Common Issues

### Invalid Credentials

- **Issue**: The integration fails to connect, indicating invalid credentials.
- **Solution**:
  - Double-check the username and password you entered.
  - Ensure you are using the same credentials as those used in the ActronAir Neo mobile app.
  - Reset your ActronAir Neo account password if necessary.

### Connection Errors

- **Issue**: The integration cannot connect to the ActronAir Neo system.
- **Solution**:
  - Verify that your ActronAir Neo system is online and accessible.
  - Ensure that your Home Assistant instance has internet access.
  - Restart Home Assistant and try again.

### Entities Not Updating

- **Issue**: The entities (temperature, humidity, etc.) are not updating as expected.
- **Solution**:
  - Check the refresh interval setting; a higher interval may delay updates.
  - Use the `force_update` service to manually trigger a data refresh.
  - Inspect the Home Assistant logs for any related error messages.

### Integration Not Appearing After Installation

- **Issue**: The ActronAir Neo Integration does not appear in the list of available integrations after installation.
- **Solution**:
  - Ensure that the integration is correctly installed in the `custom_components` directory.
  - Restart Home Assistant to load the new components.
  - If using HACS, ensure it is up to date.