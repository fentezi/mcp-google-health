# Privacy policy

Last updated: 2026-12-19

googlehealth-mcp is a self-hosted, open-source server. Each person runs their own instance with their own Google OAuth client. The project operates no shared service and receives no user data.

## Data accessed

With your consent, your instance reads data from the Google Health API, such as heart rate, sleep, steps, weight, and exercise. Access is read-only when you grant the read-only scopes listed in `example.env`.

## Data use and sharing

- Health data is fetched only when a connected MCP client requests it, and is returned to that client.
- If the client is an AI assistant, its provider processes the data under its own privacy policy.
- The server does not sell data, use it for advertising, or send it to anyone else.

## Storage

- The server does not store health data.
- It stores your Google OAuth token in a file on the machine that runs it.

## Revoking access and deleting data

Remove the app in your [Google Account connections](https://myaccount.google.com/connections) and delete the token file.

## Contact

Open an issue at <https://github.com/fentezi/mcp-google-health/issues>. Do not include health data.
