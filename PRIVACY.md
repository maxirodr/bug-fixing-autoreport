# Privacy Policy

**bug-fixing-autoreport** is a Claude Code plugin that runs entirely on your local machine.

## Data Collection

This plugin does **not** collect, store, or transmit any personal data or telemetry.

## How It Works

- All code generation and file modifications happen locally in your project
- The `/api/errors` endpoint is created in **your** server, under **your** control
- The `/bug-report` command fetches logs from **your own** server using a token **you** configure
- No data is sent to third-party services or to the plugin author

## Log Data

Error logs are stored on your server in your configured log directory. Access to these logs is protected by a token you generate. The plugin author has no access to your logs or servers.

## Contact

For questions, open an issue at https://github.com/maxirodr/bug-fixing-autoreport/issues
