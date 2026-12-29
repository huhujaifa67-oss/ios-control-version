# IMRAN Extraction Control

Central control repository for all IMRAN Extraction versions.

## Main Control

- status.json: Global ON/OFF and active version.
- config.json: System configuration.
- versions/: Individual version settings.

## Version Structure

Each version has its own status.json.

Example:
- versions/v1/status.json
- versions/v2/status.json
- versions/v3/status.json

## Version ID Management

The Telegram bot reads status.json
and adds IDs to the selected active version.
