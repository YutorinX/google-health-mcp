# Privacy policy

This policy covers the instance of google-health-mcp run by the owner of this
repository for their own use. It is not a public service: only Google accounts
listed in the server's `ALLOWED_EMAILS` can sign in.

## What the server reads

With your permission, the server reads your Google Health data (activity,
sleep, heart and body measurements, profile and device settings) through the
Google Health API. It asks Google only for read-only access and never writes,
changes or deletes your data.

## What the server stores

- **Health data:** nothing. Each request is read from Google and passed
  straight back to the AI agent that asked for it.
- **Your Google sign-in:** not on the server. The refresh token is encrypted
  (AES-256-GCM) inside the tokens handed to your agent, and the server keeps no
  copy.
- **Logs:** request logs contain no email addresses and no health data. Users
  appear only as short anonymous IDs.

Once an answer reaches your AI agent, it becomes part of your chat history with
that agent's provider and is handled under that provider's terms.

## Sharing

The server does not sell, share or transfer your data to anyone. Data goes only
from Google to the agent you connected.

## Revoking access

Remove the app at <https://myaccount.google.com/permissions>. This invalidates
every token the server has issued for your account. You can also remove the
connector from your AI agent.

## Contact

Open an issue on this repository. For security problems, see
[SECURITY.md](SECURITY.md).
