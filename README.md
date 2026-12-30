# pi-accounts

Several logins per provider in [pi](https://pi.dev), switched per session with `/switch`.

pi keeps one login per provider. pi-accounts registers a copy of a built-in provider for each
account, under the provider ID `<provider>-<name>`: `anthropic-work`, `anthropic-personal`,
`openai-codex-personal`. Each copy signs in with `/login` like any provider, keeps its own login
in `auth.json`, and is refreshed by pi. `/switch` moves the current session to another account and
keeps the conversation. Other sessions stay on their own account.

```
pi install git:github.com/advtszn/pi-accounts
```

## Use

```
/switch add work anthropic        # adds anthropic-work
/login                            # choose "Anthropic (work)" and sign in
/switch add personal anthropic    # adds anthropic-personal
/login                            # choose "Anthropic (personal)"
/switch anthropic-personal        # this session moves to the personal account
/switch                           # pick from a list; ✓ marks the current account
/switch remove anthropic-personal
```

`/switch` suggests account IDs, providers and subcommands as you type.

When you switch, pi-accounts picks a model in this order:

1. The same model ID on the new account.
2. pi's default model for that provider.
3. The provider's first model.

The thinking level carries over. When you switch to another provider, earlier thinking blocks
don't carry over, and the first reply re-reads the whole conversation without a prompt cache.

## Config

Accounts live in `~/.pi/agent/accounts.json`:

```json
{
  "accounts": [
    { "name": "work", "provider": "anthropic" },
    { "name": "personal", "provider": "anthropic" }
  ]
}
```

`provider` is a pi built-in provider ID. The account's provider ID is always `<provider>-<name>`.

Once a provider has accounts and no login of its own, its plain models are hidden, so `/model`
lists each model once per account. To move an existing login onto an account:

1. Sign in to the account with `/login`.
2. Run `/logout` on the plain provider.
3. Run `/reload`.

To start new sessions on an account, set `"defaultProvider": "anthropic-work"` in `settings.json`.

## MCP servers that follow the account

An `mcp.json` entry with `auth: { provider }` always sends the same login. To have a server sign
in with the session's account instead, list it in `~/.pi/agent/account-mcp.json`:

```json
{
  "servers": {
    "example": {
      "provider": "anthropic",
      "url": "https://mcp.example.com/mcp",
      "exposure": "deferred"
    }
  }
}
```

The other fields are the same as an `mcp.json` entry. Each server is re-registered with the new
account's login when you `/switch`. When the session is on another provider, the server keeps the
account it last used, or the provider's first account.

## Limits

- pi-accounts copies providers from pi's own files, which aren't a public API. A pi update that
  moves them breaks `/switch add` with an error that says so.
- Changing an account's name changes its provider ID, so you sign in again under the new name.
- Check your provider's terms for using several accounts.

MIT
