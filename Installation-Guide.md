This guide provides step-by-step instructions to install the ActronAir Neo Integration for Home Assistant. You can install the integration via HACS (recommended) or manually.

## HACS Installation (Recommended)

### Prerequisites:
- [HACS](https://hacs.xyz/) must be installed in your Home Assistant instance.

### Steps:

1. **Open HACS**:
   - Navigate to HACS in your Home Assistant sidebar.

2. **Search for the Integration**:
   - Use the search bar to find "ActronAir Neo."

3. **Install the Integration**:
   - Select "ActronAir Neo" and click the "Install" button.

4. **Restart Home Assistant**:
   - After installation, restart Home Assistant to activate the integration.

5. **Configuration**:
   - Go to Configuration > Integrations in Home Assistant and add the "ActronAir Neo" integration.

### Troubleshooting:
- **Integration not found in HACS**: Ensure that HACS is updated to the latest version.
- **Installation fails**: Check the Home Assistant logs for any errors, and report them on GitHub if needed.

## Manual Installation

### Steps:

1. **Download the Integration**:
   - Download the latest version of the ActronAir Neo integration from the [GitHub releases page](https://github.com/domalab/ha-actronair-neo/releases).

2. **Copy the Files**:
   - Copy the `actron_air_neo` folder into your Home Assistant `custom_components` directory.

3. **Restart Home Assistant**:
   - Restart Home Assistant to load the new integration.

4. **Add the Integration**:
   - Go to Configuration > Integrations and add "ActronAir Neo."

### Troubleshooting:
- **Directory Structure**: Ensure the folder structure in `custom_components` is correct: `custom_components/actron_air_neo`.
- **Integration not appearing**: Verify that the files are in the correct directory and that Home Assistant has been restarted.